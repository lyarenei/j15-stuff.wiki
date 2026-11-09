# Investigation: robot and dock LEDs

**Status:** open (static analysis plus saved logs; the `chassis.ui_led`
config switch was tried on the robot, nothing else). Addresses are for the builds in
[research-workflow](research-workflow#binaries-examined).

## Goal

Find out who drives the button LEDs on the robot and the light on the dock,
and whether they can be switched off (for example at night) or used to show
a custom state.

## Summary

- `manager_node` decides the LED state from a fixed table (work status →
  LED mode and colour). There is **no setting** that turns the LEDs off, and
  Do-Not-Disturb doesn't touch them.
- The LEDs do go dark by themselves: 5 minutes after the robot goes idle
  (Sleep), and 5 minutes after charging completes on the dock (standby, see
  [standby-and-charging-investigation](standby-and-charging-investigation)).
- `data_node` has a config switch, `chassis.ui_led`, that forces colour 0
  into every LED command. Tried on the robot: it does **not** switch the
  LEDs off. The main button shows a dim white with a red tint instead of
  white. It doesn't touch the dock light.
- The IPC requests are tiny (3 bytes for the robot, 9 for the dock), and
  `manager_node` only re-sends an LED when its wanted value changes, so a
  local program's own request would stay until the next state change.

## IPC requests

Both are `mass` request/reply topics (`ipc:///tmp/<topic>`, nanomsg REQ/REP;
see [firmware-internals](firmware-internals#mass-ipc-usrliblibsample_pluginso)).
The reply is a 4-byte task id.

| Topic | Request | Evidence |
|---|---|---|
| `mcu-request-set-led` | `[0]` LedType, `[1]` LedDisplayMode, `[2]` LedColor | `MCUNanoProxy::SetLed` (manager @0xa17230), `MCUNanoStub::_mcuSetLedDisplayCallback` (data @0x78e100) |
| `mcu-request-station-led` | `[0]` LedWaterStaMode, `[1]` LedDisplayMode, `[2]` strength, `[4..5]` period ms (u16), `[6]` R, `[7]` G, `[8]` B | `_mcuSetWaterStationLedDisplay` (data @0x78d090) |

### Robot LEDs

`DataCore::SetLed` (@0x5f8190) → `LedDevice::SetLed` (@0x6a30a0) →
`ProtocolV3::_sendLedDisplay` (@0x6f9fd0), which logs
`send ui led cmd: type=%d, freq=%d, color=%d, id=%d` and sends MCU frame
command `0x23`: u16 sequence id, u8 `0x02`, u8 type, u8 freq, u8 color,
u8 `100` (constant, probably brightness).

`LedDisplayMode` is converted to the `freq` byte in `LedDevice::Init`
(@0x6a2fa0). The blink rates come from `data-*.json`
`chassis.led_display.twinkle_fast`/`twinkle_slow` (Hz, sent as Hz × 10):

| Mode | freq sent | Meaning |
|---|---|---|
| 0 | 0 | off |
| 1 | 255 | on |
| 2 | 20 (25 for LED type 4 on this robot type) | fast blink |
| 3 | 10 (5 for LED type 4) | slow blink |
| 4 | 254 | not known (breathing?) |

`LedColor` (name table built at manager @0x5abf4c): 0 none, 1 red, 2 green,
3 blue, 4 white, 5 orange, 6 purple.

`LedType`:

| Type | LED | Basis |
|---|---|---|
| 1 | main (power/start) button | on in Standby and Cleaning, slow blink while charging (behaviour in the table below) |
| 2 | home/dock button | on only while returning; red at low battery |
| 3 | unused | always (off, none) in the table, never sent |
| 4 | Wi-Fi | `CDataNode::SetWifiLed` (@0x9683e0) always uses type 4 |
| 6 | auxiliary indicator | fast blink from `CtrlBleLedDisplay` (@0x777820), slow blink in VoiceInteraction; the physical LED isn't identified |

When `chassis.ui_led` is false (`DataConfig+0x20e`, copied to
`LedDevice+0x78`), `LedDevice::SetLed` takes a separate path (@0x6a3184)
that writes colour 0 into the command and keeps the `freq` byte from the
mode. The motor controller doesn't treat colour 0 as "off", see
[the test](#test-chassisui_led-false).

### Who decides

`clean_robot::manager::LedCtrl::UpdateLedStatus(WorkStatus, WSStatus)`
(@0x7ded90) looks the work status up in a `std::map` built in
`CCentralController::Initialize` from a 17-entry table at rodata `0xab1130`
(9 bytes per entry). (mode, colour) per LED:

| WorkStatus | LED 1 | LED 2 | LED 6 |
|---|---|---|---|
| 0 | off | off | off |
| 1 Cleaning, 3 Standby, 11 MapExplore, 12 MapExplorePause, 15 OnStation, 16 Cruising, 17 CruisePause, 18 TargetReminder, 19 BridgeCheck | on, white | off | off |
| 4 Sleep | off | off | off |
| 6 Error | slow blink, red | off | off |
| 7 GoingHome, 8 GoingHomePause, 13 GoingStation, 14 GoingStationPause | on, white | on, white | off |
| 20 VoiceInteraction | off | off | slow blink, white |

Status 2 (Paused) and 10 (Relocation) are remapped through
`CCleanCtrl::GetRelocationNextState`. Status 9 (Manual) isn't in the table,
so the LEDs keep their last state.

Overrides in code:

- OnStation with the dock status Charging, MopDry or MopHotDry: LED 1 slow
  blink, white.
- OnStation with the dock status ERP (standby): LED 1 and LED 2 off.
- Returning with battery ≤ 15 %: LED 2 red.

Dock status (`WSStatus`) values: 0 Idle, 1 Charging, 2 InjectWaterToRobot,
3 WorkClean, 4 MopDry, 5 MopHotDry, 6 Err, 7 ChargeDone, 8 ERP, 9 SelfClean,
10 CollectDust, 11 CutHair, 12 WaitCharge, 13 DrainWaterTank.

The Wi-Fi LED is separate: `CDataNode::CtrlWifiLedDisplay(WifiStatus)`
(@0x969fa0), 0 off, 1 slow blink, 2 fast blink, 3 on, 4 restore the previous
state. It is called on Wi-Fi status messages from `iot_node` and on standby
entry/exit.

### Dock LED

`LedCtrl::UpdateStaLedStatus` (@0x7de820) → `CDataNode::SetStaUiRgbStatus` →
`SetWaterStationLedRgb(color, mode, strength=100, period=3000)` (@0x9695f0)
→ `SetWaterStationLedMode(LedWaterStaMode=11, …, r, g, b)`. It only runs
while the dock's BLE heartbeat is alive. The capability flag
`waterStationLed` (1 or 2) only selects the dock LED flavour.

Saved logs show white as `r=0xb4 g=0x5a b=0x5a` with effect 1 in normal
states, and colour none with effect 0 on standby entry.

## What the saved logs show

| Command | Robot state |
|---|---|
| `type=1 freq=10 color=4` | on the dock, charging |
| `type=1 freq=255 color=4` | Standby, or charging finished |
| `type=1 freq=0 color=0` | Standby → Sleep (after the 300 s sleep timer), and standby (ERP) entry |
| `type=2 freq=255 color=4` | going to the dock |
| `type=2 freq=0 color=0` | docked |
| `type=4 freq=25 color=4` | Wi-Fi connecting |
| `type=6 freq=0 color=0` | boot |

## Test: `chassis.ui_led` false

An edited copy of `/usr/navi/data-V15Overseas.json` (`"ui_led": false`) was
bind-mounted over the original from `/tmp`, and `data_node` was killed so
that `track` restarted the stack (the new `data_node` was up 4 s later).
Nothing was written to flash, so a reboot undoes it.

Commands in the `data_node` log afterwards, robot docked and fully charged:

| Command | Seen on the robot |
|---|---|
| `type=6 freq=0 color=0` | (LED not identified) |
| `type=1 freq=255 color=0` | main button **dim white with a red tint** |
| `type=1 freq=10 color=0` | sent briefly during start-up, not observed separately |

- Colour 0 with `freq=255` is not dark. The motor controller lights the LED
  dimly in an off-white colour. Only `freq=0` (mode off) is dark, as in
  Sleep.
- The home button and the Wi-Fi LED were dark, but no command for types 2
  and 4 was sent after the restart, so this says nothing about colour 0 on
  those LEDs.
- The dock light stayed on, white. As expected: it goes through
  `mcu-request-station-led`, which doesn't look at `ui_led`.

So the switch alone only dims the main button, and it also replaces the red
error blink and the red low-battery signal with the same dim colour.

## Do-Not-Disturb and settings

No LED function is reachable from the DND path: `_controllerRepeatTimer`
(@0x783fd0) only changes the volume, the child lock and
`CStationController::SetDndStatus` (which makes the dock skip automatic dust
collection). No LED or light key exists among the setting names (only the
camera fill light).

## Can a local program drive the LEDs?

- Sending is possible in principle: open another REQ socket on
  `ipc:///tmp/mcu-request-set-led` and send 3 bytes. Not tried; whether the
  REP side accepts a second client wasn't verified.
- `CDataNode::SetLed` (manager @0x96e040) keeps a per-type cache and only
  sends when the wanted mode or colour for that type changes. A custom state
  therefore survives until the next transition that changes that LED. The
  cache doesn't know about foreign writes, so a transition back to the value
  the manager last sent won't repaint the LED.
- The dock LED is cached per colour/mode too, with occasional forced updates
  (`SetStaLedForceUpdate`, @0x96a0f0).

## Options for "LEDs off"

1. Set `chassis.ui_led: false` in a bind-mounted `data-V15Overseas.json`.
   Tested: dims the main button, doesn't switch it off, and doesn't cover
   the dock light.
2. A small helper that sends `{1,0,0}`, `{2,0,0}`, `{4,0,0}`, `{6,0,0}` and
   a dock request with colour none, and repeats them after state changes
   (following `[SetLed]` lines in the manager log), during a time window.
3. A binary patch that makes `UpdateLedStatus`/`UpdateStaLedStatus` return
   early.
4. Option 1 plus a one-instruction patch in `data_node`, so that the
   `ui_led`-off path also sends `freq=0`: at @0x6a31a4 (file offset
   `0x2a31a4`) replace `strb w2, [sp, #0x52]` (`e2 4b 01 39`) with
   `strb wzr, [sp, #0x52]` (`ff 4b 01 39`). The config switch then really
   means "robot LEDs off". Untested. Every LED type goes through this
   store when the switch is off, the Wi-Fi LED (type 4) included. The dock
   light isn't covered.

Options 1, 3 and 4 are static (always off). Only option 2, or a patch in
`manager_node` that asks `CCleanCtrl::IsInDNDTime` (@0x9550d0), can follow
the Do-Not-Disturb window.

A docked, fully charged robot already blanks LED 1 and the dock LED after
5 minutes through standby, so the gain is mostly for the charging phase and
the Wi-Fi LED.

## Open questions

- Does the REP socket accept a second client while `manager_node` is
  connected?
- What does freq 254 look like? What does colour 0 look like on the home
  button and the Wi-Fi LED?
- Which physical LED is type 6? Is the Wi-Fi LED lit during standby?
