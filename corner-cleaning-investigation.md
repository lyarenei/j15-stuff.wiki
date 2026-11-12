# Investigation: cleaning closer into corners

**Status:** open. Mapped by static analysis; none of the switches has been tested on the robot.

## Question

Can the robot clean corners better, or is corner behaviour fixed in the
firmware?

## Summary

- Corner and edge behaviour isn't hard-coded. The wall-follow code in
  `/usr/lib/libmotion.so` has several special corner and edge routines, each
  behind a flag. The flags come from `planner.json` (`wall_follow.common`)
  and some can be overridden at runtime through the cloud protocol.
- **Vacuum-only cleans:** the "edge deep vacuum" routine is off, and has been
  off in every saved log. Valetudo can already turn it on: its
  **"Collision-avoidant navigation"** switch sends exactly this setting
  (toggle `0x31`). The firmware applies it only when the robot is vacuuming
  without mopping.
- **Mopping cleans:** the corner routine already runs (`edge_deep_cleaning`
  follows the mop extension switch). The logs show it finding inner right
  angles.
- The firmware also has an inner-corner manoeuvre that uses a swing-out
  side brush (`wf_side_brush_action_enable`). The J15 Pro Ultra has no such
  brush (only the J15 Max Ultra does), so it doesn't apply here.
- "Fish tailing" (`wf_fish_tailing_enable`, `false`) can't be switched from
  the app protocol on this firmware. It isn't a separate manoeuvre: it mostly
  piggybacks on gap deep cleaning and on its own changes the wall distance
  by about 1 mm, see [Fish tailing](#fish-tailing-motionconfig0xaf). The
  30° "fish tail action" in the logs is part of the furniture-legs routine
  and already runs.

Everything below is static analysis of the binaries listed in
[research-workflow](research-workflow#binaries-examined), plus the
saved planner logs (about five weeks of them). None of the switches has been
tested on the robot yet.

## How a corner setting reaches the wall-follow code

```
app / Valetudo
   │  MSmart SETTING 0x9C (SET_VARIOUS_TOGGLES), payload [toggle_id, value]
   ▼
manager_node  CIotCommunicationHandler::handleIotMsg0x02_0x9C
   │  saved in CommonSettingWrap ("edge-deep-vacuum", ...)
   │  CCentralController::_updatePlannerSwitchForSweepMopMode
   │  (sends each flag only in the matching cleaning mode)
   ▼
planner_node  PlannerCore::Enable* → PlannerRuntime::SetEnable*
   │  overwrites the planner.json value in PlannerConfig,
   │  then PlannerConfig::set_motion_wallfollow_config
   ▼
libmotion.so  MotionConfig (singleton) → wall-follow state machines
```

### The 0x9C toggle IDs

`handleIotMsg0x02_0x9C` (`manager_node` `0x81d390`) reads the toggle ID
from frame byte 13 and the value from byte 14. It looks the ID up in a
`std::map<uint8_t, switchType>` built in `main` from a static table at
`0xac9440` (46 pairs), then jumps through a table at `0xac8920`. On this
firmware every ID maps to the same number as its case, and unsupported IDs
get an error reply.

Corner and edge related IDs (handler addresses are the jump table targets):

| ID | Handler | Setting | Valetudo capability |
|---|---|---|---|
| `0x26` | `0x81f2c0` | mop extension (`SetMopExtendSwitch`) | MopExtensionControl |
| `0x2e` | `0x81f1a0` | gap deep cleaning (`SetGapDeepCleaningSwitch`) | MopTwistControl (V2) |
| `0x2f` | `0x81f1e8` | furniture legs (`SetFurnitureLegsCleaningSwitch`) | MopExtensionFurnitureLegHandlingControl |
| `0x31` | `0x81f230` | **edge deep vacuum** (`CommonSettingWrap` key `edge-deep-vacuum`, log `switch edge deep vacuum:%d`) | **CollisionAvoidantNavigationControl** |
| `0x16` | none | not supported on this firmware (Valetudo calls it `SUPER_TAIL_FLICK_CLEANING`) | MopTwistControl (V1, not used on the J15 Pro) |

Valetudo code (Hypfer/Valetudo `06cfc72`):
`backend/lib/robots/midea/capabilities/MideaCollisionAvoidantNavigationControlCapability.js`
enables with `[0x31, 0x01]` and reads `edge_deep_vacuum_switch` from the
status. Enabling Valetudo's switch turns **on** edge deep vacuum. The name
suggests careful driving, but the firmware routine it turns on is the
closer-to-the-wall behaviour described below. The setting is per robot, not
per clean.

### Which flags reach the planner, and when

`CCentralController::_updatePlannerSwitchForSweepMopMode` (`0x77cc50`)
sends one `FlagMode` per setting. It checks `SweepMode::IsInSweep()` /
`IsInDrag()` on each send:

- **Edge deep vacuum** (`FlagMode` 19, stored at `CCentralController+0x7c5`
  by `_edgeDeepVacuumAction`): sent as the stored value when the robot is in
  vacuum-only mode, otherwise as `0`.
- **Mop extension, edge deep cleaning, gap, furniture legs** (`FlagMode`
  13–16): sent as the stored value only while mopping.

The saved logs match. `enable_mop_extend`, `enable_edge_deep_cleaning`,
`enable_gap_deep_cleaning` and `enable_legs_deep_cleaning` flip to `1` when
a mopping clean starts and back to `0` afterwards. `enable_edge_deep_vacuum`
is `0` in all 50 log lines.

### Runtime overrides of `planner.json`

`PlannerRuntime::SetEnable*` writes straight into `PlannerConfig`, at the
same offsets `WallFollowConfig::LoadConfig` (`0x5951c0`) fills from
`planner.json`. Runtime switches therefore override the JSON values. If
`IsFastRouteActive()`, the value is cached and applied later.
`set_motion_wallfollow_config` (`0x5707a0`) then copies it into
`MotionConfig`.

| `planner.json` key (`wall_follow.common`) | Stock value | `PlannerConfig` | `MotionConfig` | Runtime switch |
|---|---|---|---|---|
| `wf_mop_control_enable` | `true` | `+0x438` | `+0xad` | `SetEnableMopExtend` |
| `wf_obs_wheel_action_enable` | absent | `+0x439` | `+0xb7` | `SetEnableObsWheelControl` |
| `wf_side_brush_action_enable` | **absent** | `+0x43a` | `+0xb6` | none |
| `wf_legs_circular_enable` | `false` | `+0x43d` | `+0xae` | `SetEnableLegsDeepCleaning` |
| `wf_fish_tailing_enable` | `false` | `+0x43e` | `+0xaf` | `SetEnableSwingTailCleaning` (no manager sender found) |
| `wf_gap_mop_enable` | `false` | `+0x43f` | `+0xb0` | `SetEnableGapDeepCleaning` |
| `wf_ai_circular_enable` | `false` | `+0x440` | `+0xb1` | none |
| `wf_edge_deep_cleaning_enable` | `false` | `+0x441` | `+0xb2` | `SetEnableEdgeDeepCleaning` |
| `wf_edge_deep_vacuum_enable` | `false` | `+0x442` | `+0xb3` | `SetEnableEdgeDeepVacuum` |

The stock JSON leaves these `false` because the app switches set them at
runtime. A missing key probably reads as `false`: the loader clears the
default before each `GetJsonVal<bool>`, but this hasn't been checked any
further.

## What the routines do (`libmotion.so`)

`MotionConfig` lives in `planner_node`. `libmotion.so` reaches it through
the GOT slot at `0x1faae8`.

### Edge deep vacuum (`MotionConfig+0xb3`)

- `BackwardMotion::_enterBackward` (`0x1242a0`) calls
  `_isEdgeDeepVacuumTrigger` (`0x123f40`). When that's true, it logs
  `edge deep vacuum occur,backward 25 mm` and backs off only 25 mm, instead
  of the usual distance for a virtual (lidar) bumper.
- The trigger needs the flag on, a lidar **virtual bumper** during wall
  follow, and `WallFollowDataMngr::IsEdgeDeepVacuumTrigger` (`0x142f80`).
  That function fits a line to lidar points 175–280 mm away in the front
  ±29° and accepts the event if the line is roughly perpendicular to the
  robot (|angle| within 0.1 rad of 90°) and a side wall is perceived
  (`GetSideWallPerceptionResult`). In other words, it fires when the robot
  meets a wall head-on while following another wall: an inner corner.
- `MoppingMotion::_enterStart` (`0x1673e0`) also uses it to choose a corner
  manoeuvre when the robot isn't mopping (log prefix `10`):
  - outer right angle → `10 A` (manoeuvre type 1);
  - inner right angle → `10 C` (type 3), **only if**
    `wf_side_brush_action_enable` is on (`MotionConfig+0xb6`) and a motion
    check returns false (not identified);
  - otherwise `10 cannot find special mop env`.

  So with stock `planner.json`, edge deep vacuum gives the shorter back-off
  at inner corners, plus the outer-corner manoeuvre. The inner-corner
  manoeuvre also needs `wf_side_brush_action_enable`, a swing-out side brush
  that the J15 Pro Ultra doesn't have (see [Side brush hardware](#side-brush-hardware)).

### Edge deep cleaning with the mop (`MotionConfig+0xb2`)

- In `MoppingMotion::_enterStart`, the mop corner mode is
  `edge_deep_cleaning && WallFollowDataMngr::GetMopExtendEnv() && arg`.
- Log prefixes: `01` = mop corner mode only, `10` = vacuum only, `11` = both,
  `00 f` = neither.
- Also read by `WallFollowMotion::_checkEdgeDeepActionEnable` (`0x16b5b0`)
  and `TrackingMotion::_runonceTrackWallState`.
- Seen in the logs: `01 A` 16×, `01 B` 41×, `01 cannot find special mop env`
  240×, `find inner right angle` 56×, `entry InnerRightAngleState` 41×, plus
  `_forwardLeaveConner` / `_recoverPose` steps. No `10` or `11` lines, which
  is consistent with edge deep vacuum always being off.

### Fish tailing (`MotionConfig+0xaf`)

`MotionConfig+0xaf` is read in five places, all listed below. Nothing in
`WFCircularMotion` reads it.

- **`WallFollowDecision::GetTrackingValue`** (`0x151500`), zone-following
  modes 2 and 5 only. Normally it returns `MotionConfig+0x154`, which is 184
  in the logs (`WFDecision::GetTrackingValue - mode=2, value=184`, same for
  mode 5; it matches `wf_line_laser_tracking_value`/`wf_psd_tracking_value`).
  With fish tailing on it returns `MotionConfig+0x1a4` instead, plus 5 when
  `WallFollowDataMngr::GetOnCarpetStatus()` is true. `+0x1a4` is set to 185
  by the `MotionConfig` constructor (`str w6, [x3, #0x1a4]`, `w6 = 0xb9`)
  and `PlannerConfig::set_motion_wallfollow_config` never writes it (it writes
  `+0x1a0` and `+0x1a8`). So the tracking target goes from 184 to 185 off
  carpet and to 190 on carpet: about 1 mm.
- **`TrackingMotion::_runonceTrackWallState`** (`0x17ef90`). While tracking a
  wall, `fish_tailing || _isGapDeepCleanTrigger()` adds the encoder distance
  to a counter (`this+0x2c8`). Once the counter is over 80 mm **and**
  `_isGapDeepCleanTrigger()` is true, it clears the counter and stops
  tracking with result 22 (`0x180b90`), which is the gap deep-clean action.
  `_isGapDeepCleanTrigger` (`0x17e9b0`) is
  `GetIsGapEnvStatus() && GetMopExtendEnv()`, and `GetIsGapEnvStatus`
  (`0x13ffa0`) returns false unless `wf_gap_mop_enable`
  (`MotionConfig+0xb0`) is on. Fish tailing alone only fills the counter;
  the action still needs gap deep cleaning.
- **`FindwallFSM::RotateByDegreeState::react`** (`0x15d930`). If
  `MotionConfig+0x131` is set (from `PlannerConfig+0x56d`, key not
  identified), the rotate-done threshold is 0.4 unless fish tailing **or**
  gap mop is on, in which case it's 0.1 (as it is when `+0x131` is clear).
  Fish tailing and gap mop are treated the same here.

The `fish tail action trigger / ready in / finish` log lines come from
`WFCircularMotion::_renewCrossObsByLegsEvents` (`0x15f9f0`), the
furniture-leg circling state machine (`RunLegsCrossObsActions`, sub-state at
`this+0x770`). The robot turns about 30° in place with the mop extended
(the `degree` values differ by 30). It doesn't read `MotionConfig+0xaf`. The
saved logs show 42 of these sequences with `wf_fish_tailing_enable` off, so
it belongs to furniture-legs handling, which is already on while mopping.

**Conclusion:** turning on `wf_fish_tailing_enable` with a `planner.json`
override would move the wall-tracking target by 1 mm (6 mm on carpet), and
would otherwise behave like a partial gap deep cleaning. Gap deep cleaning
is already available as Valetudo's "Mop twist" switch (toggle `0x2e`). The
override isn't worth doing.

### Why the mop corner routine often logs "cannot find special mop env"

`01 cannot find special mop env` (241 times in the saved logs, against 57
`01 A`/`01 B`) is **not** a miss rate for real corners.

**When it runs.** `WFMotionFSM` enters `MoppingState` (log
`MoppingState::entry`, `start wallfollow mopping`) every time wall tracking
is interrupted: after a bumper or virtual bumper stop, after
`tracking lost!` (54 times, the wall ends), and after a find-wall rotation.
`MoppingMotion::_enterStart` then checks for a corner each time, so most
calls happen away from corners.

**Inner corner test** (`MoppingMotion::_isInnerRightAngleEnv`, `0x167230`):

- Two lidar windows from `_getLidarValidPoints`, each described by
  `{angle_from, angle_to, max_dist, min_dist}` floats:
  - side wall: `0x1b90c0` = 360° → 315°, 170–300 mm;
  - front wall: `0x1b90b0` = 315° → 180°, 170–350 mm.
- `_innerAngleCal` (`0x161ad0`) returns false (no log line) unless at least
  one window has more than 20 points. Each line angle is the **mean of the
  angles between consecutive points** (`atan2`, wrapped to 0–360°). The side
  angle is computed with a −90° shift when the wall-follow direction
  (`this+0x2fc`) is 4. If the front window has fewer than 2 points, the front
  angle is the constant **180**. That's the `line angle:…,180.000000` seen in
  the logs, and it means no wall within 350 mm in front.
- Corner if `60° < front − side < 110°` (immediates `0x42700000` at
  `0x167324` and `0x42dc0000` at `0x167310`). These are code constants, not
  `planner.json` keys.

What the saved logs show, per `_innerAngleCal` line (front − side):

| Result | Count |
|---|---|
| no front wall (180) | 158 |
| 0–9° (front window sees the same straight wall) | 28 |
| 10–29° | 26 |
| 30–59° | 31 |
| **60–109°: inner corner found** | **56** |
| ≥ 110° | 6 |

Every calculation between 60° and 110° was accepted, and none outside it,
so the gate works as coded. Most "cannot find" results had no wall in front
at all. The open question is the **30–59° band**. The front window is 135°
wide and starts right next to the side window, so near a corner it can
contain points from both walls. Their mean then falls between the two wall
directions, and a real right angle could be measured as 40–50°. In several
of these cases, the next calculation a few seconds later (after the robot
moved) did find the corner. The corner lines don't show where the
robot was, but the pose lines in the same logs do (checked below).

**Outer corner test** (`_isOuterRightAngleEnv`, `0x167080`) uses
`_rightAngleCal` (front sentinel 90) and a ±15° check
(`fmov s1, #15.0` at `0x167198`). 16 found. The lines with a side − front
of −80° to −90° (70) are inner corners seen by the outer test and are
correctly rejected.

**Checked against the robot's position.** `UpdatePose - BodyPose x, y, θ`
(mm, degrees, about every 0.2 s) gives the pose for each calculation. Two
corrections to the table above:

- The `find inner right angle` lines don't come from the mopping decision.
  They come from the wall-follow circling start (`WFCircular::_enterStart -
  start Circular for mode:5,reason:16` and similar). The mopping
  `_enterStart` that follows measures again from the same spot, after the
  robot has started turning. That's why 13 of the 41 `01 B` decisions show
  30–59° and 8 show 10–29°: the corner was already found, and the manoeuvre
  still ran.
- Counting only the first calculation of each mopping decision leaves
  **18 `cannot find` results in the 30–59° band**:

  | Case | Count |
  |---|---|
  | same spot (≤ 6 cm) as a corner found within ±10 s, so handled anyway | 4 |
  | same spot as a corner found on another pass (minutes apart), measured 48–60° | 4 |
  | no corner ever found at that spot | 10 (7 of them ≥ 45°; 3 are one spot in a row) |

So over the four saved mopping jobs the logs show 4 likely missed corners,
plus up to 10 unknown cases, against 57 handled ones. The 4 were found on
another pass anyway. Whether the 10 unknown cases are corners needs their
position on the map. The fit is in
[obstacle-avoidance-investigation](obstacle-avoidance-investigation#planner-coordinates-on-the-valetudo-map)
(`BodyPose` mm / 1000 = planner metres).

**Decision:** the threshold stays at 60°. At most a few corners per job
would gain, and the missed ones seen so far were cleaned on another pass.
The 10 unknown cases weren't checked against the map.

**Possible change (not pursued):** lowering the 60° bound (for example to 45°,
`0x42340000`) would let the 30–59° band through. That needs a patched
`libmotion.so` (bind mount, as for the other patches). The risk is running
the corner manoeuvre (rotate, push into the corner, back out) at obstacles
or angled walls that aren't corners. To check first: compare the position
(`BodyPose`) of the 10 unknown 30–59° cases against the map.

### Others

| Flag | Read by | Notes |
|---|---|---|
| `fish_tailing` | `WallFollowDecision::GetTrackingValue`, `FindwallFSM::RotateByDegreeState::react`, `TrackingMotion::_runonceTrackWallState` (2×) | see [Fish tailing](#fish-tailing-motionconfig0xaf). Not read by `WFCircularMotion` |
| `gap_mop` | `WallFollowDataMngr::GetIsGapEnvStatus`, `FindwallFSM::RotateByDegreeState::react` | |
| `legs_circular` | `WFCircularMotion::_isNeedLegsCircular` | |
| `ai_circular` | `TrackingMotion::_isVirtualBumperTrigger`, `WallFollowDecision::_ableCrossAIObstacle` | |

### Side brush hardware

`planner_node` has `BrushCommand::SetExtendSideBrushAction` /
`SetBrushStretchAction` (called from `MotionManager::Run` via
`SendBrushAndObsWheelCommandToMcu`). `data_node` has a
`side_brush_right_control` mission server, right side brush angle
calibration (`_sideBrushRightBrushAngleTo45`, `CalibrationManager`) and the
topic `mcu-request-set-right-side-brush-raise`. `manager_node` knows the
errors `ERROR_CONTRACT_SIDE_BRUSH_RIGHT` and `ERROR_BUMPER_SIDE_BRUSH_RIGHT`.
The code supports a right side brush that swings out.

**The J15 Pro Ultra doesn't have it.** The extending side brush is a
feature of the J15 Max Ultra (the unit examined has none). The
firmware is shared between models, and the saved logs contain no side brush
angle feedback and no `BrushCommand` lines, which fits. Keep
`wf_side_brush_action_enable` off on the Pro Ultra. That rules out the
`10 C` inner-corner manoeuvre in vacuum-only mode.

## Options

1. **Turn on Valetudo's "Collision-avoidant navigation" switch.** No patch
   needed. It enables edge deep vacuum for vacuum-only cleans. It's the
   safest first test.
2. **Override `planner.json`** with a bind mount over `/usr/navi/planner.json`
   (as planned for `manager_node`, see
   [room-order-investigation](room-order-investigation#packaging-roomorder)).
   Changes to try one at a time:
   - `wf_fish_tailing_enable: true` (low value, see
     [Fish tailing](#fish-tailing-motionconfig0xaf));
   - the lidar wall-tracking distances (`wf_lidar_crtl_SET_DISTANCE` 200,
     `wf_lidar_tracking_value` 190, `virtual_bumper` distances 170–227 mm):
     smaller values bring the robot closer to walls. This is riskier: more
     bumps and getting stuck.

   Keys that a runtime switch controls (edge deep vacuum and cleaning, gap,
   legs, mop extension) are overwritten by the switch, so set those through
   Valetudo instead. `planner_node` has to be restarted after mounting.
3. **Patching `libmotion.so` / `planner_node` code.** Not needed for any of
   the above.

## Verification

1. Note the current value: `GET_STATUS` → `edge_deep_vacuum_switch` in
   Valetudo, or the `planner` log line
   `PlannerCore::EnableEdgeDeepVacuum - [receive] enable_edge_deep_vacuum=`.
2. Turn on Collision-avoidant navigation and run a **vacuum-only** room
   clean. Expect `enable_edge_deep_vacuum=1` at the start, then
   `edge deep vacuum occur,backward 25 mm` and `WFMopping::_enterStart - 10 ...`
   lines at corners.
3. Compare the corners against a clean with the switch off (same room).

## Where things are

| What | Where |
|---|---|
| 0x9C handler | `manager_node` `CIotCommunicationHandler::handleIotMsg0x02_0x9C` (`0x81d390`), ID table `0xac9440`, jump table `0xac8920` |
| Mode gating | `manager_node` `CCentralController::_updatePlannerSwitchForSweepMopMode` (`0x77cc50`), `_edgeDeepVacuumAction` (`0x77d910`) |
| Runtime → config | `planner_node` `PlannerRuntime::SetEnableEdgeDeepVacuum` (`0x5bcb50`) and siblings, `PlannerConfig::set_motion_wallfollow_config` (`0x5707a0`), `WallFollowConfig::LoadConfig` |
| Fish tailing | `libmotion.so` `WallFollowDecision::GetTrackingValue` (`0x151500`), `TrackingMotion::_runonceTrackWallState` (`0x180998`, `0x181f4c`), `_isGapDeepCleanTrigger` (`0x17e9b0`), `FindwallFSM::RotateByDegreeState::react` (`0x15dbf8`); legs fish-tail action `WFCircularMotion::_renewCrossObsByLegsEvents` (`0x15f9f0`) |
| Corner routines | `libmotion.so` `MoppingMotion::_innerAngleCal` (`0x161ad0`), lidar windows `0x1b90b0`/`0x1b90c0`, `BackwardMotion::_enterBackward`, `_isEdgeDeepVacuumTrigger`, `WallFollowDataMngr::IsEdgeDeepVacuumTrigger`, `MoppingMotion::{_enterStart, _isInnerRightAngleEnv, _isOuterRightAngleEnv, _isArrivedConner}` |
| Planner logs | `/userdata/logs/app/planner/planner.*.log[.gz]` (`[COV] WFMopping`, `WFBackwardMotion`, `PlannerCore::Enable*`) |
| Valetudo | `MideaCollisionAvoidantNavigationControlCapability.js`, `MideaMopTwistControlCapabilityV2.js`, `MideaMopExtension*.js` |
