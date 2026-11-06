# Valetudo patches: design and rationale

Research and design notes for the patched Valetudo build (a patch series on
top of an upstream release tag). Build, install and patch-editing
instructions are in the repo: see the
[Valetudo guide](https://github.com/lyarenei/j15-stuff/blob/master/docs/valetudo.md) and
[docs/valetudo-patches.md](https://github.com/lyarenei/j15-stuff/blob/master/docs/valetudo-patches.md). The patch files are in
[`valetudo/patches/`](https://github.com/lyarenei/j15-stuff/blob/master/valetudo/patches).

**Status:** the build with patches 0001–0031 runs on the robot: the API reports
release `2026.10.0`, the robot connects to the dummycloud, the updater is
disabled and the stock binary is backed up.

## Goal

Fix or extend behaviour in Valetudo's Midea driver (for example the room
order, see [room-order-investigation](room-order-investigation)) without
waiting for upstream, and without forking the whole project.

## Why rebuild instead of patching the robot

- The Valetudo binary is a [pkg](https://github.com/yao-pkg/pkg) bundle:
  Node 22, all JavaScript and the web UI in one static aarch64 file, with
  the JS compressed (Brotli, no bytecode). There is nothing to edit in
  place.
- Valetudo has no plugin or hook system.
- Patching the compressed snapshot in the binary is fragile and breaks on
  every release.
- A runtime patch is possible: with `PKG_EXECPATH` set to the binary's own
  path, the pkg runtime runs an external script instead of the bundled
  entry point (`yao-pkg` 6.6.0 `prelude/bootstrap.js:77-89`), which could
  monkey-patch the bundled modules. It was rejected: it depends on pkg
  internals and Valetudo's internal names, breaks silently on upstream
  changes, and can't change the frontend.

So the repo keeps a **patch series on top of an upstream release tag**,
builds a full binary from it on a computer, and replaces `/userdata/valetudo`
on the robot. Exported patches use `--no-signature --zero-commit` so diffs
between versions stay small.

## Environment finding: missing BusyBox applets

An early install attempt failed because `tr` and `nohup` aren't linked on the
robot ([hardware](hardware#useful-tools-already-on-the-robot)). The old
Valetudo was stopped but the new one couldn't start. Without `tr`, the
captured environment was also empty, so a manual start would have lost
`VALETUDO_CONFIG_PATH`. The installer now falls back to `busybox` applets.
Nothing supervises Valetudo on the robot, so the installer always starts it by
hand.

## Patches

Base: Valetudo `2026.10.0`. Patches 0001–0024 touch only the Midea driver and
`backend/lib/msmart`, and are based on static analysis; they are untested on
the robot. Patches 0025–0028 (room order) and 0029–0031 (tank levels) are verified on the robot. The `#` column refers to the mismatch table in
[valetudo-comparison](valetudo-comparison#all-mismatches).

| Patch | What it does | # |
|---|---|---|
| 0001 | Robot error codes from the firmware table (fixes 1-19..1-24, 1-81, 1-83; adds 1-25..30, 1-86, 1-95, 1-165, 1-168..172) | 23–30 |
| 0002 | Dock error codes: 100 is dust collection (no longer an error), 103/104 dirty tank full/missing, fixed and added codes | 31–34 |
| 0003 | Work status 3 is paused (resumable), not docked | 3 |
| 0004 | Dock status byte only read while on the station | 4, 41 |
| 0005 | Area and time split at 255; exact area from bytes 39–40 when it agrees | 16 |
| 0006 | Volume isn't reported as 0 during DND silence | 17 |
| 0007 | Water levels between presets are reported, not overwritten | 7 |
| 0008 | Operation mode 5 read as vacuum and mop (6 = customized clean stays unknown); fix the field updated after a change | 8 |
| 0009 | Fan levels 0 and 5 reported as off / max | 18 |
| 0010 | `MSmartToggles.setToggle`: 0x9C writes check the reply, used by the capabilities | 35 |
| 0011 | Reply checks for 0xC7, 0x56, 0x5C, 0x5E | 36 |
| 0012 | State poll after an error event | 37 |
| 0013 | Mop drying getter accepts modes 0–7 | 5 |
| 0014 | Wash frequency / intensity quirks also write the custom pair | 6 |
| 0015 | AI obstacle classification options relabelled normal / smart / super | 2 |
| 0016 | "AI Carpet Detection" title and description for carpet bit 3 | 10 |
| 0017 | "Edge Deep Vacuum" quirk replaces collision-avoidant navigation (J15 Pro Ultra) | 1 |
| 0018 | "Gap Deep Cleaning" quirk replaces mop twist (J15 Pro Ultra) | 12 |
| 0019 | Quirks: criss-cross, zigzag to end | unexposed |
| 0020 | Quirks: AI carpet avoidance, curtain detection, big object recognition, fall-down detection, stuck spot marking | unexposed |
| 0021 | Quirks: continuous cleaning, child lock follows DND, narrow zone recharge, cross bridge | unexposed |
| 0022 | Unknown floor materials 1/4 logged at debug level | 19 |
| 0023 | Wi-Fi scan on the J15 Pro Ultra | 47 |
| 0024 | Quirks use `setToggle` too | 35 |
| 0025 | Parse the room info reply (ACTION 0x28) | |
| 0026 | Room info writer (SETTING 0x2B v2) | |
| 0027 | `MideaRoomOrderHelper`: ordered cleanups | |
| 0028 | Custom segment order on the J15 Pro Ultra | |
| 0029 | Core: `water_tank` consumable type with `clean` / `dirty` sub types (backend, MQTT names, frontend) | |
| 0030 | Tankwatch state file reader and consumable monitoring capability (J15 Pro Ultra, only if the file exists) | |
| 0031 | Dock panel tiles show the estimated tank level and a low warning | |

Room order (0025–0028) works with or without the `roomorder` firmware patch:
if `/usr/navi/manager_node` is a mount in `/proc/mounts`, the request order
is sent as is. Otherwise, or when a selected room already has a stored
`cleanSeq`, Valetudo writes `cleanSeq` = 1..N before the cleanup and
restores the old values once the robot is done. The pending restore is kept
in `robot.implementationSpecificConfig.roomOrderRestore` in the Valetudo
config, so it survives a restart. Details in
[room-order-investigation](room-order-investigation) and
[valetudo-comparison-room-info](valetudo-comparison-room-info).

Tank estimates (0029–0031) come from the `tankwatch` daemon on the robot
(see [water-tank-investigation](water-tank-investigation); usage in the [tankwatch guide](https://github.com/lyarenei/j15-stuff/blob/master/docs/tankwatch.md)). Valetudo
only reads `/userdata/tankwatch/state.json` (cached by mtime; a missing,
malformed or version != 1 file means no estimate) and never talks to the
robot about it. If the file exists at startup, the J15 Pro Ultra registers a
consumable monitoring capability with two percent consumables, "Clean Water
Tank" (water left) and "Dirty Water Tank" (space left). Resetting one (user
refilled or emptied the tank) creates the empty flag file
`/tmp/tankwatch.reset-clean` or `/tmp/tankwatch.reset-dirty`, which the
daemon applies within about 2 s. Without the file nothing changes, so a
restart is needed after installing tankwatch for the consumables to appear.
`tankwatch-uninstall` renames the file to `state.json.uninstalled`, so after
the next restart the consumables and tiles are gone; install and uninstall
print `./install.sh valetudo-restart <ip>` when the patched build is
installed; they do not restart Valetudo themselves.
The dock tiles pick up the estimate on every state update with a station
code: while the firmware says ok, they read "~62% left" (clean) or "~26%
full" (dirty, 100 minus the space left) and turn yellow, making the panel
"Not OK", when tankwatch flags the tank as low. Firmware states empty, full
and missing keep their text and colour.

Not done: per-room fan/water/route settings. They only take effect in
operation mode 6 ("customized clean"), which also moves vacuum-only rooms to
the front, and they need a new frontend dialog. Not implemented yet.

## Startup and config facts

- How Valetudo is started on the robot is not known; the installer doesn't
  assume a start script. After a reboot the robot's own boot scripts start it.
- Valetudo reads its config path from `VALETUDO_CONFIG_PATH` (otherwise
  `/tmp`). The config path is taken from the running process.
- The binary is built from a pkg Node 22 base; it starts on the robot's
  kernel like the stock one.
- Build facts (stock 2026.10.0, no patches, macOS arm64): about 35-45 s,
  37 MB output (static-pie aarch64 ELF). The backend build needs the OpenAPI
  schema generated first (`npm run build_openapi_schema`).
