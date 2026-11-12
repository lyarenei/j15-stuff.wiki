# Investigation: IR receivers and remote control

**Status:** open (static analysis only; nothing tried on the robot).
Addresses are for the builds in
[research-workflow](research-workflow#binaries-examined).

## Goal

The firmware config has `chassis.remote_ir: true` and code for an "IR
remote". Find out whether the robot can be driven by an infrared remote.

## Summary

- The four IR receivers used for docking are ordinary Linux **rc-core**
  devices: `gpio-ir-receiver` nodes that show up as `rc0`–`rc3`, each with
  a raw lirc device and an input event device.
- The firmware decodes ten remote keys, but acts on only two of them, and
  only in exhibition (showroom) mode. There is **no consumer remote
  function**.
- Because the receivers are standard kernel devices, a small daemon could
  read them and turn any NEC remote into a controller (start, stop, home,
  play a sound, ...) without patching a firmware binary.

## Kernel side

Device tree (`/sys/firmware/fdt`):

| Node | GPIO | Keymap |
|---|---|---|
| `ir-front-right` | `<0xbf 0x3>` | `rc-midea-robot` |
| `ir-front-left` | `<0xbf 0x4>` | `rc-midea-robot` |
| `ir-back-right` | `<0xbf 0x5>` | `rc-midea-robot` |
| `ir-back-left` | `<0xbf 0x6>` | `rc-midea-robot` |

Boot log:

```
Registered IR keymap rc-midea-robot
rc rc0: gpio_ir_recv as /devices/platform/ir-front-right/rc/rc0
rc rc0: lirc_dev: driver gpio_ir_recv registered at minor = 0, raw IR receiver, no transmitter
input: gpio_ir_recv as /devices/platform/ir-front-right/rc/rc0/input1
```

and the same for `rc1`–`rc3` (`input2`–`input4`). Only the NEC protocol
decoder is registered. The keymap `rc-midea-robot` is compiled into the
kernel; its scancode → keycode table isn't in the dumps (no kernel image).
On the robot it can be read with `EVIOCGKEYCODE_V2`.

## `data_node`

`device_node::NaviInputEventIo::Init` (@0x74e6b0) opens
`/dev/input/by-path/platform-ir-{front,back}-{left,right}-event`.
`_irEventProcess(RobotIr, input_event)` (@0x74dc30) handles two event kinds:

- `EV_MSC`/`MSC_SCAN`: the raw scancode, `0x51`–`0xF8`, goes through a byte
  table at `0x8727f0` into dock-beacon bits per receiver. This is the
  docking signal.
- `EV_KEY` with value 1 or 2: `_remoteIrSignalGet(keycode)` (@0x74d1f0)
  produces a `RemoteIrData{valid, signal}`. It is published only when
  `chassis.remote_ir` is true. A key release publishes signal 0.

| Linux keycode | RemoteIrSignal |
|---|---|
| `0x66` KEY_HOME | 2 |
| `0x67` KEY_UP | 3 |
| `0x6c` KEY_DOWN | 4 |
| `0x69` KEY_LEFT | 5 |
| `0x6a` KEY_RIGHT | 6 |
| `0x1d2` KEY_FN_F1 | 7 |
| `0x1d3` KEY_FN_F2 | 8 |
| `0x1d4` KEY_FN_F3 | 9 |
| `0x151` | 10 |
| `0x150` | 11 |
| anything else | 0 |

`IrReceiverDevice::_remoteIrCallBack` (@0x69a870) puts the signal into the
MCU status message for the manager and logs `remote ir signal=%d`.
`_dealRemoteIrCmd` (@0x69a720) only acts in the module-test mode; its
up/left/right handlers are empty.

## `manager_node`

`CCentralController::_ProcMcuRemoteIR(RemoteIrSignal)` (@0x980a00, called
from `MCUStatusCallback`), edge-triggered:

| Signal | Action |
|---|---|
| 2 (KEY_HOME) | `ExhibitionControlAction::ExecuteDeviceControl(5, 1)` → hair-cutting demo (`remote ir cut hair begin/end`) |
| 3 (KEY_UP) | `ExecuteDeviceControl(5, 2)` → toggles a lift demo (`_executeDeviceUpDown`) |
| 4–11 | logs `no need executing` |

`ExecuteDeviceControl` (@0x8f76e0) returns with `machine is not in
exhibition mode` unless the exhibition switch is set (setting
`exhibition-mode`, `0x9C` toggle `0x1f`). Saved logs show
`exhibition_mode:0`, and no remote-IR line at all.

## Feature idea: any-remote control

A daemon on the robot reads the four input devices (or `/dev/lirc0`–`3`)
and maps scancodes to actions through Valetudo's local REST API or the
`audio_node` player. With NEC remotes no decoding should be needed: rc-core
is expected to deliver `MSC_SCAN` events for every decoded frame, whether or
not the keymap knows the code. This is to be confirmed on the robot (see the
checks below).

To check on the robot first:

- Do the input devices deliver `MSC_SCAN` for a non-Midea NEC remote?
  (`/sys/class/rc/rc0/protocols` lists the enabled decoders.)
- Does `data_node` tolerate a second reader? It doesn't appear to grab the
  devices, but this wasn't verified.
- Do a remote's scancodes collide with the dock beacon range `0x51`–`0xF8`?
  A colliding code would look like a dock signal to the docking logic.
- The dock's own beacons arrive on the same receivers, so the daemon must
  ignore that range anyway.
