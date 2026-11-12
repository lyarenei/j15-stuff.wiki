# Investigation: standby (ERP) and charge protection

**Status:** open (static analysis plus saved logs; nothing tried on the
robot). Addresses are for the builds in
[research-workflow](research-workflow#binaries-examined). The motor
controller's firmware isn't in the dumps, so what it does with a command is
inferred.

## Goal

Understand the robot's low-power modes and the "charge protect" request,
to see whether standby power can be lowered or the battery treated more
gently.

## Summary

- **Standby ("ERP") is already active.** 5 minutes after charging completes
  on the dock, the robot lowers the CPU clock, puts the motor controller and
  the dock into low power and switches the button LEDs and the dock light
  off (the Wi-Fi LED wasn't checked). Wi-Fi stays up. Undocking wakes it;
  that is the only exit seen in the logs. Per the code, keys, task starts and
  app control wake it too.
- **Charge protect is a thermal interlock**, not a battery-care feature: it
  is switched on when the dock's temperature sensor reads 46 °C or more, and
  raises fault 161.
- No request sets a charge limit. The only charge-control lever is the
  dock's charge MOSFET request, used around mop washing.

## Power modes

| Mode | Trigger | Effect |
|---|---|---|
| Sleep (WorkStatus 4) | 300 s "Sleep Timer" in Standby (`_EnterSleepStatus`, manager @0x771c70) | `McuSwitchMode(1)`, LEDs off |
| ERP (dock status 8) | 300 s after ChargeDone on the dock, see below | CPU powersave, MCU and dock low power, LEDs off |
| DOE | requested by the motor controller (MCU status SleepMode 1 → `_ProcMcuEnterDoeMode`, @0x980c70) | `sync()`, LED 2 red, dock low-power mode 3, `McuSwitchMode(6)`. Never seen in the saved logs; what makes the controller ask for it isn't known |
| `/usr/bin/midea_lowpower.sh` | referenced only from `iot_node`'s factory-test code | kills everything, radios off, suspend to RAM. Not part of ERP |

Both capability flags are set for this robot type
(`UpdateRobotCapability` logs `ERP[1] DOE[1]`).

## ERP entry

`CCentralController::_CheckAndStartERPTimer` (@0x785300) starts a
single-shot timer of **300 000 ms** (the constant at `0x7853e0`:
`mov x1,#0x93e0; movk x1,#0x4,lsl #16`) when all of these hold:

- the ERP capability is set;
- WorkStatus is 15 (OnStation);
- the dock status is 7 (ChargeDone);
- two dock-info bytes (`this+0xaa0` zero, `this+0xa98` non-zero; meaning not
  established);
- the camera isn't streaming (`MediaCtrl::IsStreamPushing()`; otherwise it
  logs `camera openning, not start ERP`).

Wi-Fi, cloud state and Do-Not-Disturb play no part. When the timer fires,
`_EnterERPModeWithCheck` (@0x772980) re-checks and calls
`CCleanCtrl::EnterERPMode` (@0x9054c0). The order below matches a complete
entry in the saved logs:

1. `McuSwitchMode(5)`: data_node logs `Notify Mcu Begin lowpower mode`, MCU
   WorkMode 7 → 5.
2. `SetWSLowPowerMode(2, 0xFFFF)`: dock low power (topic
   `mcu-request-station-low-power-mode`).
3. `CPlannerNode::SetWorkingMode(2)`.
4. `SetLowPowerMode(true)` (topic `mcu-request-set-low-power-mode`, one
   byte). In data_node this only sets flags; no MCU frame is built.
5. `/etc/erp_mode.sh true true`: CPU governor `powersave` at 408 MHz, DMC
   governor `powersave`, line lasers off (`/sys/class/midea/lls_power`).
6. With `manager.json` `RobotSetting.IsOpenErpProcessFreeze` = 0 (shipped
   value): SIGPROF to every node, whose handler only raises the `mass`
   poll timeout to 200 ms. With 1, `FreezeProcessByName` (@0x929160) would
   be used on the same list (not analysed).
7. `CStationController::SetStationErpState(true)`: ChargeFSM
   `[ChargeDone]->[Erp]`, dock status 8, which turns LED 1 and the dock
   light off (see [ui-leds-investigation](ui-leds-investigation)).

`iot_node` and the network link stay up; frames keep flowing in the log
after entry.

### Dock low-power request

`mcu-request-station-low-power-mode`: `{u8 mode, pad, u16 time}`
(`_mcuSetWaterStationLowPowerMode`, data @0x78cfd0) →
`BleStation::SetWaterStationLowPowerMode` (@0x778fa0), dock frame command
`0x2B` sub-command 9. Observed: mode 1 at every boot, 2 on ERP entry, 1
(time 300) on ERP exit; mode 3 only in the DOE path.

## ERP exit

Everything goes through `CCleanCtrl::ExitERPMode` (@0x9058d0), which undoes
the steps above (`McuSwitchMode(1)`, dock mode 1, SIGWINCH to restore the
100 ms timeouts, `/etc/erp_mode.sh false true`, ...).

Wake sources:

- **The robot leaves the dock** (`BackMoveAction::InDockStatusChangedProcess`,
  @0x8ec570). This is the exit seen in the saved logs.
- **A "wake message"** while the dock status is 8 (`CStateStation::OnStateTick`,
  @0x9e8570; `CCleanCtrl::IsWakeMsg`, @0x955590, 30-entry table at rodata
  `0xb08af0`): robot keys, dock keys, every clean/dock task start, app
  control, go-to-point, cruise, voice commands.
- **An IoT frame of type `0x02`** (`OnRecvIotFrame`, @0x810a44,
  `[ERP] recv %s message, ExitERPMode.`), gated by an integer setting that
  is probably `IsOpenErpProcessFreeze`.
- **IPC:** `manager-request-exit-erp-mode` (`_managerExitERPMode`,
  @0x8b7c80); `iot_node` uses it before an OTA. Its counterpart
  `manager-request-enter-erp-mode` (@0x8b7b90) calls `EnterERPMode` with no
  condition check. `monitor_node` has the words `entererp`, `exiterp` and
  `lowpower`.

MCU WorkMode values, inferred from log order: 1 Stop, 2 Clean, 3 Dock,
4 Manual, 5 low power, 6 sleep, 7 charge, 10 device control.

## Charge protect

Call chain: `CStationCtrl::SetStationTaskStatus` (@0xa723c0) →
`CheckWaterStationTemperature` (@0xa6d3d0, the only caller) →
`MSetChargeProtect(bool)` (@0xa430d0, logs
`temperature[%d] switch_(0x%d)`) → vtable → `CCentralController::SetChargeProtect`
(@0x773550) → `CDataNode::SetChargeProtect` (@0x96b490) → topic
`mcu-request-set-charge-protect`.

`SetChargeProtect` has no direct callers. The many `bl 0x773630` lines that
a disassembler labels `<…SetChargeProtectEb+0x10>` call a different, unnamed
function that follows the two-instruction thunk at `0x773620`.

The temperature is a signed byte in the dock status (`WaterStation+0xc`):

| Dock temperature | Result |
|---|---|
| ≤ 44 °C | protect off |
| 45 °C | no change |
| ≥ 46 °C | protect on, unless a suppress flag is set for the current dock task (probably the heated phases) |

Switching it on also raises robot fault `0xA1` (161). In data_node,
`ChassisDevice::SetChargeProtect` (@0x651700) logs
`Machine Set Charge Protect %d` and writes MCU control command `0x0A` (on)
or `0x0B` (off) through `ProtocolV3::_sendMcuCommand` (@0x6fba60), frame
command `0x26` (u16 sequence id, u8 operation).

MCU control commands recovered from all writers:

| Op | Function |
|---|---|
| 1 | reset MCU software |
| 2 / 3 | power off / cancel power off |
| 4 / 5 | enter / exit no-battery mode |
| 6 / 7 | enter / exit no-error mode |
| 8 / 9 | enter / exit thread-monitor mode |
| `0x0A` / `0x0B` | charge protect on / off |
| `0x0C` / `0x0D` | no-cliff-sensor mode on / off |

The saved logs contain only `0x0C`/`0x0D`. Charge protect was never sent.

### Battery care

Nothing in data_node sets a charge limit: `charge_voltage_limit`,
`charge_current_limit` and similar names are log fields only
(`LogManager::UlogBatteryRegister`, @0x628ed0). The battery setters are
`reset-battery-data`, `set-battery-fan` and the no-battery mode.

The one lever is `mcu-request-enable-charge-mos` (`{bool enable, u16 time}`,
`CDataNode::SetWaterStationEnableChargingMos`, manager @0x968d10): the dock
opens its charge MOSFET around mop washing, and data_node logs
`[BATD] robot charging mos off/on`. A "stop charging at N %" daemon would
have to be built on it. Not analysed further: what happens when the MOSFET
stays open for hours, and whether the manager's ChargeFSM (`WaitCharge`,
`MSG_STALIB_NO_CHARGING`) fights it.

## Possible changes

- A different standby delay: patch the constant at `0x7853e0`.
- Force or block standby from a script through the two
  `manager-request-*-erp-mode` topics (for example to enter standby while
  charging isn't complete, or to keep the robot awake for a custom daemon).
- Extend `/etc/erp_mode.sh` (bind mount) to cut more rails, as the factory
  script does: `/sys/class/midea/lds_power`, `audio_pa_power`.
- `IsOpenErpProcessFreeze: 1` for deeper savings. Risky: untested path, and
  a frozen `iot_node` has to be woken by the IoT-frame hook.

## Open questions

- What do the motor controller and the dock switch off in low-power modes
  5 and 2? Does the lidar motor stop?
- Wall power when awake, in ERP, and with extra rails off.
- Are custom daemons and Valetudo polling affected by the 408 MHz CPU clock
  and the 200 ms poll timeout?
- Right after the logged entry the MCU charge status went 2 → 0. Top-up
  charging in standby is presumably handled by the motor controller.
