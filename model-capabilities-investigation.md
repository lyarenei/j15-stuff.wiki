# Investigation: what separates the models and docks

**Status:** open (static analysis plus saved logs; nothing tried on the
robot). Addresses are for `manager_node`, for the builds in
[research-workflow](research-workflow#binaries-examined).

## Goal

One firmware image serves every J15 variant and several older robots.
Find out how it tells them apart, and whether a cheaper model can use
features of a more expensive one.

## Summary

- The firmware keys everything on two numbers that come from hardware:
  the **robot type** reported by the motor controller, and the **board
  series** reported by the dock. Each selects a set of capability flags.
- For the robot, the flags that higher J15 types add are tied to parts:
  an extending side brush, an obstacle (threshold) wheel, a side brush
  lift. The only software-only differences are two default settings
  (`edge-deep-vacuum` and `threshold-detect` start switched on), and both
  can already be toggled on any type.
- For the dock, series `0x20` (the unit examined) has water heating, hot
  drying of the charge plate, self-clean and dust collection. It has no
  detergent dosing, no electrolysed water and no turbidity sensor; other
  series do.
- The firmware supports an **automatic water refill and drain kit** on
  dock series `0x20`. The dock reports whether one is fitted; with it the
  plumbing flags switch on.

## Where the two numbers come from

- **Robot type:** `MCUStatus::RobotType`, reported by the motor
  controller. data_node caches it in `/oem/midea/device.robot_type`
  (`McuSensorSave::SaveRobotTypeToFile`, data_node @0x76e800) and the
  other nodes log it at start (`robot type is 26`). The unit examined is
  `0x1a`. data_node also picks its controller protocol and GPIO handling
  by this number, so it isn't just a feature switch.
- **Dock board series:** byte `0x19` of the dock status
  (`MCU::WaterStation`), logged as `board_series[0x20]`. Bit 4 of byte 5 is
  `isAutoPlumbInstalled` (0 on the unit examined).

`ManagerRuntime::UpdateRobotCapability` (@0x7df810) logs
`robot_type[0x1a] StationType[0x20]`. `StationType` only matters for
values 1–5 (older docks): they change the dock LED flavour, and 3 sets
`eleWater`.

## Method

Both capability functions are long chains of constant stores. They were
run in an emulator (Unicorn) for every input value, with calls skipped,
and the resulting flag bytes compared. The meaning of a flag comes from
the functions that read it: a `ldrb` at the flag's offset right after
`ManagerRuntime::GetIns()`, or through the capability pointer at
`CCentralController+0xb98`.

## Robot capability flags

`ManagerRuntime+0x100…+0x132`. The names in the first rows are from the
firmware's own log line; the rest are described by their readers.

| Offset | `0x1a` | Meaning (reader) |
|---|---|---|
| `0x100` | 0 | eleWater: electrolysed water (set by dock type 3) |
| `0x101` | 1 | carpetBoost |
| `0x102` | 0 | waterBox |
| `0x103` | 1 | liftMop |
| `0x104` | 1 | collDust |
| `0x105` | 1 | ERP |
| `0x106` | 1 | DOE |
| `0x107` | 1 | waterStationLed (1 or 2) |
| `0x108` | 0 | carpetInfoShow (`GetMapLayers`, `_PrepareCleanRecord`) |
| `0x109` | 1 | hair cutting (`SetCutHairDevice`, `StationAction::IsNeedCutHair`) |
| `0x10a` | 1 | innerWaterBox |
| `0x10b` | 1 | dualFluid (`SetStationInjectFluidSwitch`) |
| `0x10c` | 1 | selfFreq (`IsSupportSelfCleanFreq`) |
| `0x113` | 0 | `IsSupportMopAutoDry` |
| `0x116` | 0 | water pump handling (`MSetWaterBumpSpeedWithDelay`) |
| `0x118` | 0 | older LED and standby variant |
| `0x119` | 1 | four-LED handling (`LedCtrl::UpdateLedStatus`) |
| `0x11b` | 1 | dock charge-switch handling (`ChargeFSM`, `_isStaCloseChargeMosOk`) |
| `0x11c` | 0 | `CheckArriveWhenCleanMop` |
| `0x11d` | 1 | `SetStationCollectDust` |
| `0x11e` | 1 | mop extension (`SetMopExtendSwitch`) |
| `0x11f` | 1 | standby script variant (`EnterERPMode`) |
| `0x121` | 1 | roller brush modes (`RollBrushMode::Run`, entering carpet) |
| `0x122` | 0 | **side brush lift** (`_ProcCarpetStatusForLiftSideBrush`, `SideBrushMode::Run`, key event DismantleSideBrush) |
| `0x123` | 1 | carpet status from the motor controller |
| `0x125` | 1 | camera fill light (`MediaCtrl::_CameraLedInit`) |
| `0x127` | 1 | `_ctrlSideBrushByMotionStatus` |
| `0x128` | 1 | cooling fan (`FanCtrl::_isNeedOpenFan`) |
| `0x129`–`0x12b` | 1 | IoT frame layouts (`0x59`, status, `0x28`, `0x2B`) |
| `0x12c` | 0 | **extending side brush** (`SetExtendSideBrushControlRightToPlanner`, `DeviceManager`) |
| `0x12d` | 0 | **obstacle wheel** (`SetObsWheelControlRightToPlanner`, `CrossBridgeRollBrushMode`, bridge crossing) |
| `0x12e` | 0 | a bit in the ACTION `0x59` capability frame |
| `0x12f` | 100 | camera fill light brightness |
| `0x130` | 0 | default `edge-deep-vacuum` = on (`CreateCommcfgHandle`, @0x7954c0) |
| `0x131` | 0 | reply layout of QUERY `0x93` |
| `0x132` | 0 | default `threshold-detect` = on (`CreateCommcfgHandle`, @0x795524) |

Not listed: `0x10d`–`0x112`, `0x114`, `0x115`, `0x117`, `0x11a`, `0x120`,
`0x124`, `0x126` (readers found, purpose not clear, or no reader found).

### Other types compared with `0x1a`

| Type | Differences |
|---|---|
| `0x16`, `0x1c` | + `0x122` (side brush lift) |
| `0x1d` | + `0x12c`, `0x12d`, `0x12e`, `0x130`, `0x131`, `0x132` |
| `0x1e` | as `0x1d`, with `0x12f` = 30 |
| `0x1f` | + `0x12c`, `0x131`; − `0x10c`, `0x121`, `0x124` |
| `0x1b` | − `0x10a`, `0x10c`, `0x121`, `0x124`, `0x129` |
| `0x15`, `0x17`, `0x10`, `0x0c`, `0x18`, `0x19` | older sets: no DOE, different LED and dock handling, fewer brush and carpet flags |
| `0x06`–`0x0b`, `0x0e`, `0x0f`, `0x13` | much smaller sets |
| anything else | all flags zero (`robot_type_[%d] is not defined`) |

Which type number is which product isn't in the firmware; the number
comes from the motor controller. `0x1d`, `0x1e` and `0x1f` set the flag for
the extending side brush that the Max Ultra is sold with.

`ManagerRuntime::GetSuctionType` (@0x7e0020) returns the same suction
config type (4) for every type from `0x15` to `0x1e`, and all J15 product
directories share one `data-V15Overseas.json`, so the suction table isn't
split by tier in this firmware.

## Dock capability flags

`CStationCtrl::UpdateStationCapability` (@0xa6a5a0) fills
`CStationCtrl+0x36e…+0x38f` from the board series.

| Offset | Series `0x20` | Meaning (reader) |
|---|---|---|
| `0x36f` | 1 | refills the robot's inner water tank (`MSetRobotSupplyWater`) |
| `0x370` | 0 | electrolysed water (`SetStationEleWater`); series 3 |
| `0x371` | 1 | dust collection |
| `0x372` | 0 | plumbing: water supply; series 7, 8, `0x22` |
| `0x373`, `0x374` | 0 | plumbing: supply and pump; **1 when the kit is fitted** |
| `0x375` | 1 | wash tray raise and speed (`MSetTurnplateRaise`) |
| `0x376` | 1 | **heats the wash water** (`MSetHotWashHeatWater`, @0xa42610) |
| `0x377` | 0 | turns hot-wash mode 1 into 2; series 8, `0x22` |
| `0x378` | 0 | detergent dosing (`MSetInjectFluid`); series 7, 8, `0x22`, and 4, 5, `0x15`, `0x18`, `0x19` with the kit |
| `0x379` | 0 | second fluid (`MSetInjectFluid2`); series 7 |
| `0x37a` | 1 | dock self-clean |
| `0x37c` | 1 | hot drying of the charge plate (`_IsNeedDryChargePlate`) |
| `0x381` | 1 | dock cleaning motor (`MSetStationCleanMotor`) |
| `0x383` | 0 | dust-collection suction level remap (`get_collect_suction_level`); series `0x28` |
| `0x388`, `0x389` | 1 | heater timing (`_setHotWashHeatWaterWithDelay`) |
| `0x38a`, `0x38b` | 0 | plumbing checks; **1 when the kit is fitted** |
| `0x38c` | 0 | waste-water handling variant; series `0x27`, `0x2a` |
| `0x38d` | 0 | **turbidity sensor** (`_isNeedDetectTurbidity`); series `0x27`, `0x2a` |
| `0x38e` | 0 | `StationTaskPrepare` variant; series `0x27`, `0x2a` |
| `0x38f` | 1 | clean-tank refill timing; cleared when the kit is fitted |

Also set for series `0x20`: `0x37f`, `0x380`, `0x382`, `0x384`, `0x386`,
`0x387` (wash and tank sequencing).

Series with the same flags as `0x20`: `0x29`. Series `0x25` lacks `0x36f`,
`0x37a` and `0x381`. Series `0x28` adds `0x383`. Series `0x27`/`0x2a` add
`0x38c`–`0x38e`.

### Water heating on series `0x20`

With `0x376` set, the firmware does send heating commands. Saved logs,
with hot-wash mode 1:

```
[STATION] [SetStationHotWashMode]-[STATION]- hot_wash_mode_[0 -> 1]
[STATION] [MSetHotWashHeatWater]-[STATION-Data]- [HEAT] mode=1 overtime=55
[CC] [SetHeatingWater] - [Data]SetHeatingWater TaskId … temp=40
```

This answers the open question in
[valetudo-comparison-features](valetudo-comparison-features): the dock of
the unit examined is treated as one that heats. Whether the water really
gets warm can only be checked at the dock.

### Detergent

`0x378` is clear for series `0x20`, so `MSetInjectFluid` never runs, even
though the robot type has `dualFluid` set. This matches a dock without a
detergent tank.

## What a lower model can and can't gain

- **Can't, without the parts:** extending side brush, obstacle wheel, side
  brush lift, detergent dosing, turbidity-based re-mopping, electrolysed
  water. data_node has drivers for the extra motors
  (`/sys/devices/platform/pwm_obstacle_motor_right/level`,
  `pwm_right_brush_outswing_right/level`, ...), but the device tree of the
  unit examined has no such nodes. It only has the side brush, roller
  brush, suction fan, hair cutter and fill light PWMs
  ([hardware](hardware#actuators)), so there is nothing for the software
  to drive.
- **Already available:** `edge-deep-vacuum` (`0x9C` toggle `0x31`) and
  `threshold-detect` (the threshold recognition toggle) are on by default
  only on types `0x1d`/`0x1e`. Both settings exist on `0x1a` too.
- **Possible with an accessory:** automatic water refill and drain, if the
  kit for this dock exists and fits. The firmware side is there for series
  `0x20`.
- **Risky idea, not recommended:** changing the reported robot type. The
  type also selects the controller protocol and which motors are driven,
  so the firmware would command parts that aren't there.

## Open questions

- Which products are types `0x1b`–`0x1f`, and which docks are series
  `0x25`, `0x27`, `0x28`, `0x2a`?
- Purpose of the unlisted flag bytes.
- Does a plumbing kit exist for the series `0x20` dock?
