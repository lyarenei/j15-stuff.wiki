# Research workflow

How the findings in these docs were produced, so the analysis can be
repeated or extended on another firmware version.

## Keep dumps out of git

Firmware and log dumps contain Wi-Fi credentials, device keys, cloud tokens
and vendor binaries. Put them in `dumps/` in this repo, which is
gitignored, along with `*.tar`, `*.bin`, `*.dtb` and `*.h264`.

A typical local `dumps/` is laid out like this:

| Path | Contents |
|---|---|
| `rootfs.tar` | `/etc /opt /usr /lib /bin /sbin` from the robot |
| `x2/` | full extraction of `rootfs.tar` (the binaries analysed) |
| `x/`, `x3/` | partial extractions (subsets of `x2/`) |
| `logs.tar`, `logs/` | `/userdata/logs` and `/var/log` before the camera fix, and its extraction |
| `dmesg.txt`, `dmesg-boot.txt` | `dmesg` after a long uptime (camera broken), and right after a reboot |
| `devicetree.dtb`, `devicetree.dts` | live device tree, and its text form |
| `filelist.txt`, `ps.txt`, `mounts.txt`, `lsmod.txt` | inventory |
| `stream.bin` | first `camera_stream` dump (32-byte shared-memory descriptors) |
| `camstream-prototype/` | pre-repo version of `camstream` |

The dumps should be **sanitized** before keeping them, and the archives
rebuilt from the cleaned folders:

- **Removed:** Wi-Fi config, device key, certificate, license and serial
  files, BLE pairing keys, cloud registration info, `authorized_keys`,
  `/etc/shadow`, SSH host keys, the Valetudo CA, the vendor
  `/usr/ssl/private.pem.key` and certificate, the voice-assistant license
  and factory test info.
- **Removed (home layout):** `/oem/slam` (saved maps, rooms, zones, dock
  position, trajectories), and the map images and pose dumps in the logs
  (`*.ppm`, `*.pgm`, `*.jpg`, `*.map.gz`, per-task `*Task-*.gz` snapshots,
  zone division, loop-checker and `slam/{local,global,wheretogo}-*` files).
- **Removed:** cloud-connection logs (`/userdata/logs/iot`) and core dumps.
- **Redacted:** CPU serial and MAC addresses in `dmesg-boot.txt`, replaced
  with `<CPU_SERIAL>` and `<MAC>`.
- **Kept:** all binaries and stock configs, the text logs, version files,
  MCU logs (`ulog_mcu.ulg-*`) and crash backtraces.

Apply this treatment to new dumps before keeping them around.
`./install.sh collect-logs` already skips `/userdata/logs/iot`, but its
archive still contains map images.

## Getting data off the robot

The robot's dropbear has no `scp`/`sftp`, so everything goes over plain ssh.

```sh
R="root@<robot-ip>"   # add -i <key> etc. as needed

# Filesystem (binaries, libraries, configs). /oem and /userdata hold device secrets.
ssh $R 'tar -cf - /etc /opt /usr /lib /bin /sbin 2>/dev/null' > dumps/rootfs.tar

# Logs (RAM-backed, lost at reboot), dmesg and the persistlog store
./install.sh collect-logs <robot-ip>

# Live device tree
ssh $R 'cat /sys/firmware/fdt' > dumps/devicetree.dtb

# Inventory
ssh $R 'ps w; mount; df -h; lsmod; ls -la /tmp /dev/shm' > dumps/inventory.txt
ssh $R 'find / \( -path /proc -o -path /sys -o -path /dev \) -prune -o -print' > dumps/filelist.txt
```

## Tools

| Task | Tool |
|---|---|
| Exported symbols (C++ class/method names) | `llvm-nm -D --defined-only <bin>` (`xcrun -f llvm-nm` on macOS) |
| Shared-library dependencies | `llvm-objdump -p <bin> \| grep NEEDED` |
| Disassembly | `llvm-objdump -d --no-show-raw-insn <bin>` |
| Decompiling | Hopper / Ghidra (used via the REA MCP server in these sessions) |
| Log strings | `strings -a -n 6 <bin> \| grep ...` |
| Device tree | [`tools/fdt2dts.py`](https://github.com/lyarenei/j15-stuff/blob/master/tools/fdt2dts.py) turns the `.dtb` into text (no `dtc` needed) |
| Cross-compiling | `zig cc -target aarch64-linux-gnu.2.17` (see the [README](https://github.com/lyarenei/j15-stuff/blob/master/README.md)) |

## Techniques that worked

**Start from log strings.** The firmware logs almost everything with the
function name (`MopCommand::SetMopSpeed - ...`). Search a string, find its
references in the disassembly, and you land in the right function.

**Watch `/tmp` and `/dev/shm`.** Every IPC topic is a socket in `/tmp`.
Shared-memory topics also have a buffer in `/dev/shm`. Comparing listings
before and after triggering something (for example `start_push`) shows which
topics it uses. The buffer size is `2 × data_size + 64`.

**Dump before decoding.** A tiny subscriber that saves raw messages to a
file (the first version of `camstream -d` did exactly this) shows the real
message layout faster than static analysis. That's how the 32-byte shared-memory descriptor was
found.

**Find struct layouts at the allocation site.** Search the disassembly for
the struct size as an immediate (`mov x0, #0x24; movk x0, #0x10, lsl #16`
for `0x100024`), then read the stores into the new object. This is how the
`VideoFrame` offsets were found.

**Reading static tables from the ELF.** For example, the planner's
MCU-to-planner enum maps are arrays of `(int, int)` pairs passed to
`std::unordered_map` constructors. Find the constructor call, work out the
array address from the `adrp`/`add` pair and the copy length, then read it:

```python
import struct
d = open("planner_node", "rb").read()
phoff, = struct.unpack_from("<Q", d, 0x20)
phentsize, phnum = struct.unpack_from("<HH", d, 0x36)
segs = []
for i in range(phnum):
    t, _, off, va, _, fsz, _, _ = struct.unpack_from("<IIQQQQQQ", d, phoff + i * phentsize)
    if t == 1:  # PT_LOAD
        segs.append((va, off, fsz))

def read(va, n):
    for v, o, s in segs:
        if v <= va < v + s:
            return d[o + va - v : o + va - v + n]

b = read(0x81a1f8, 13 * 8)  # MopStretchState map, 13 pairs
print([struct.unpack_from("<ii", b, i * 8) for i in range(13)])
```

**Check the shared libraries too.** Much of the behaviour lives in
`/usr/lib/lib*.so`, not in the `*_node` binary (`planner_node` links
`libmotion.so`, `liblocal_planning.so`, `libzone_*.so`, ...). A singleton
defined in the executable, such as `MotionConfig`, is reached from a
library through a GOT slot (`adrp`/`ldr`), not with `adrp`/`add`. Searching
the executable for its readers then finds only the writers.

**Emulate table-building functions.** A function that only turns an id
into a set of flags (a long `switch` of constant stores, such as
`ManagerRuntime::UpdateRobotCapability`) is quicker to run than to read.
Map the ELF's `PT_LOAD` segments into Unicorn (`pip install unicorn`),
point `x0` at a zeroed fake object with the id written at its offset, skip
every `bl` in a code hook, run to the return address, and dump the object.
Looping over all ids and comparing the dumps gives the per-model table
directly. The flag meanings then come from grepping the disassembly for
`ldrb` at those offsets. This is how
[model-capabilities-investigation](model-capabilities-investigation) was
done.

**Analysing logs over time.** glog lines are
`<I|W|E|F>MMDD HH:MM:SS.micro <tid>] [<TAG>] Class::Func - message`. There's
no year, and rotated `.gz` files are often truncated (read as much as
decompresses). [`tools/mop-timeline.py`](https://github.com/lyarenei/j15-stuff/blob/master/tools/mop-timeline.py) is an
example: it filters, sorts, de-duplicates and collapses repeats.

## Binaries examined

Addresses in these docs are for these exact builds:

| File | sha256 |
|---|---|
| `/usr/navi/video_node` | `e2b7334b8f4fe00ce9b095b3ae01985b8ec231bf26486341527c375e4939ffb2` |
| `/usr/navi/planner_node` | `8a3785620d62c74676b38f30b695da1eb616b61513a0a8f51f23458301c47669` |
| `/usr/navi/data_node` | `18cdaf1f01b2d98d99579bda89bfe1e73ee97a0d9bb300570a68f255f355c58e` |
| `/usr/navi/detect_node` | `8cb821f78ec413f89b73097a315e90c61bfdf47d62b2535bf3bd1eaf5fa8cf67` |
| `/usr/navi/audio_node` | `2ccbd5d1dc1e5f5b3d2d7b8715a7627357cc06c98ad3601c3ea9a3b20753792e` |
| `/usr/navi/manager_node` | `049e9d56d2c0dee98209871deb74fa31006b3bcd730e8b8abaf2d072215b50da` |
| `/usr/lib/libmotion.so` | `729c0c536dd8831886d1a5d1d35beff1eef8cb4c76f827fe5480ffee16c7f5f9` |
| `/usr/navi/planner.json` | `27e9338adeca810347c3f5567b1eb684c3ccee77215345d3fbd157ed93d229ec` |
| `/usr/bin/updateEngine` | `e6b3113a57134e99ca07ab6e11d336200d57d6c0b2d738f2454a7867edb88e38` |
| `/usr/bin/recovery` | `bc33af3f15bdccac3cb0ff5120099d51a6e23098514952bbbea80e8de952d09a` |
| `/usr/bin/midea_ota` | `ccce129ab5c3fcf36f94a6d0e2adce394f34f4fb3c35f63b60038b6fc3aa7804` |
| `/usr/lib/libsample_plugin.so` | `5b3fbca5d8421e71cdf0ffe893587ce089f7970507eacf97abfa0276d66480f1` |
| `/usr/navi/monitor_node` | `bc16626deda0a873e2c04f8408712ce7ac9c71ecfd3692e30c6f589ba755741a` |
| `/usr/navi/detect_recorder_node` | `bec1274b3118aab9fc7b793c81117bb631dc6d988596e164da70e4da52cd6a76` |
| `/usr/navi/segment_recorder_node` | `8a157cc99881421e8cc986c5257586e32a76f9a1b82b5a2aa110d5ca2fd02304` |

Check with `sha256sum` on the robot before trusting any address.
