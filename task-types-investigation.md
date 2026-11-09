# Investigation: task types Valetudo doesn't start

**Status:** open (static analysis plus saved logs; nothing tried on the
robot). Addresses are for `manager_node` unless prefixed `planner:`, for
the builds in [research-workflow](research-workflow#binaries-examined).

## Goal

`manager_node` has cleaning states that Valetudo's Midea driver never
starts: spot cleaning, "call clean" with a person search, carpet and stain
passes, a "target reminder" and a missed-area report. Find out how each
one is triggered and whether a local client that sends MSmart frames could
use it.

## Summary

| Task | Trigger | Usable from a local client? |
|---|---|---|
| Point clean | SETTING `0x04` (x, y) | yes. This is what "go to point" does: a 1 m × 1 m spot clean at the point |
| Call clean + find human | SETTING `0xD0`, TLV command `0x0C` | yes, no gate found. Needs a test that the camera finds a person |
| Skip clean | SETTING `0xD0`, TLV command `0x0D` | reachable; tags only partly decoded |
| Carpet pass before the job | SETTING `0x5E` flag bit 0 (sweep carpets first) | indirect |
| Stain clean | the planner, when it finds a stain and the switch is on | nothing to trigger |
| Local clean | a robot key event only | no |
| Target reminder | the dock asking for certain voice prompts | setting works, trigger never occurs on this hardware |
| Missed-area report | pushed once per job inside the clean record | not requestable; always empty in the saved logs |

## Shared pieces

State enum `StateType_e` (name table in `CCleanCtrl::InitPrintStrings`,
@0x957ec0): 0 Idle, 1 Pause, 2 Relocation, 3 MapExplore, 4 AutoClean,
5 RoomClean, 6 AreaClean, 7 PointClean, 8 LocalClean, 9 GoHome,
10 Charging, 11 Station, 12 Upgrade, 13 Error, 14 GoPoints, 15 StainClean,
16 TargetReminder, 17 CheckBridges, 18 FindHuman, 19 CallClean,
20 SemanticClean, 21 CarpetClean.

Every trigger is posted as a 100-byte `MsgStruct` (byte 0 message id, int
at +4 a value, byte 8 the source) through `CCleanCtrl::SetTaskProcess`
(@0x9512a0) → `MessageManager::MsgHandle` (@0x991740), which only queues.
The current state's `OnProcessingMsg` consumes it, or
`TaskManagerHelper::HandleMessage*` while a task runs. Message sources:
0 none, 1 internal, 2 app, 3 chassis, 4 station, 5 voice, 6 local voice,
7 quick action.

State changes go through `CCleanCtrl::LowPowerCheck(lowPowerState,
nextState)` (@0x959700); with the low-power flag set it plays `12.mp3` and
takes the first argument. `CCleanCtrl::StartCleanByMode` (@0x8ec860) maps a
state to its planner call.

`_initHandlerMap` (@0x810f60) registers every MSmart handler
unconditionally; there is no product or voice gate at that level.

Message ids used below: `0x09` KEY_LOCAL_CLEAN, `0x22` POINT_CLEAN, `0x2b`
GOPOINTS, `0x55` STAIN_CLEAN, `0x5b` START_TARGET_REMINDER, `0x66`
VOICE_NEW_AUTO_CLEAN, `0x67` VOICE_POINT_CLEAN, `0x68` CALLCLEAN_START,
`0x6a` FINDHUMAN_FAIL, `0x6b` CALLCLEAN_FINISHED, `0x6d` SKIP_CLEAN, `0x6e`
CARPET_CLEAN (from the `MessageManager` constructor, @0x98f500).

## Point clean (SETTING `0x04`)

`handleIotMsg0x02_0x04` (@0x7fd020) → `CCentralController::StartGoToPoint(x, y)`
(@0x775dc0) → `CCleanCtrl::SetTaskProcess(COdoData, PointType)` (@0x951ab0)
with PointType 1, which posts POINT_CLEAN (`0x22`, at `0x951c98`).
PointType 2 would post GOPOINTS, the cruise path; `StartGoToPoint` never
passes it.

State 7 → `CPlannerNode::StartPointClean(PointCleanParam{x, y, 1})`
(@0x975c30) → `planner:PlannerCore::StartPointClean` (planner:0x5a18a0),
which builds a rectangle of ±10 grid cells around the point (1 m × 1 m at
50 mm per cell) and runs it as an `AreasCleanTask`.

Status flow in the manager: GOTO_POINT → ARRIVE_POINT (plays `46.mp3`) →
POINT_CLEANING. ARRIVE_POINT_FAIL plays `184.mp3`.

So the firmware has **no drive-only "go to"** behind `0x04`. The only pure
navigation is the cruise (`0x09`, `0x2E`, see
[feature-leads](feature-leads#patrol-with-photos-setting-0x09-0x2e)).
Reading the third parameter (1) as a pass count is likely, not proven.

A second caller is `CCentralController::PerformQuickAction` (@0x786a60),
fed by a cloud JSON job queue (`workQueue` with `roomClean`, `areaClean`,
`pointClean`); not traced further.

Feature idea: "spot clean here" on the Valetudo map.

## Local clean (robot key)

MCU key event 7 → `_ProcMcuKeyEvent` (@0x984010, 300 ms debounce) →
KEY_LOCAL_CLEAN (`0x09`) → state 8 → `CPlannerNode::StartLocalClean()`
(@0x975d70). The planner (planner:0x5a0370) takes the robot's current pose,
builds a square of ±500 mm around it with the count field 2, and runs it
as an `AreasCleanTask`.

Key events (`ToString`, @0x967720): 1 PowerShortPush, 2 PowerLongPush,
3 DockShortPush, 4 MideaNetwork, 5 ThirdNetwork, 6 ResetSetting,
7 LocalClean, 8 BlueToothConnect, 9 DiagnoseMode, 10 ChildSafetyLock,
11 EnterEmcMode, 12 EnterLifeMode, 13 DismantleSideBrush.

No MSmart path exists: message `0x09` is built only in `_ProcMcuKeyEvent`.
Which button gesture makes the motor controller send key event 7 isn't
known. Never seen in the saved logs.

## Call clean and find human (SETTING `0xD0`)

`handleIotMsg0x02_0xD0` (@0x81c460) parses a TLV list from payload byte 0
(`TLV::GeneratorTLVFromIotFrame`, @0x848400):

```
repeat: tag u16 big-endian | len u8 | value[len]
```

| Tag | Meaning |
|---|---|
| `0x0001` | command, 1 byte: `0x04`, `0x0C` or `0x0D` |
| `0x0003` | sweep/mop mode, 1 byte |
| `0x0004`, `0x0005`, `0x0006` | skip-clean arguments (current zone, id list, 2-byte pairs) |

| Command | Action |
|---|---|
| `0x04` | start an auto clean; tag 3 required. `VoiceStartAutoClean` (@0x77c940) |
| `0x0C` | **call clean**; tag 3 optional (`SetCallCleanSweepMode`, @0x77cac0). `VoiceStartCallClean` (@0x77ca30) posts VOICE_POINT_CLEAN |
| `0x0D` | skip clean: `_handleSkipCleanTlv` (@0x81bac0) → `VoiceSkipCleanZone` (@0x781a30) |

The reply is `RespIotCmd(2, 0xD0, result)`: 1 for an empty TLV list, 0
otherwise, including unknown commands. Minimal call-clean payload:
`00 01 01 0C`, optionally followed by `00 03 01 <mode>`.

What happens:

1. From Idle, Pause or Station the robot enters state 18 (FindHuman). A
   running task is paused first.
2. `CPlannerNode::StartFindHuman()` (@0x9761d0). The planner's
   `FindHumanTask` (planner:0x6bc920) rotates the robot in place in steps,
   waits at each heading for a person detection from the camera, then
   turns to the person. `planner.json`: `find_target_rotate_speed` 30,
   `call_to_clean_find_range` 90.
3. The manager switches the AI masks while searching (`SetAlgoMask`,
   `SetAIFunctionMask(8)`, `StartAccumulateLaser`) and restores them after.
4. Found (FIND_HUMAN_WITH_SLAM): `GetHumanGrid()` (@0x9750b0) gives the
   person's grid position, CALLCLEAN_START moves to state 19, and
   `StartCallToClean` (@0x976130) cleans a square of
   ± `call_to_clean_radius_grids` (15 cells, about 1.5 m × 1.5 m) there.
5. Not found: `450.mp3`, stop. Clean failed: `306.mp3`.
6. When done, the paused task resumes or the robot goes home.

The only gate found is low battery. Nothing on this path checks
`functional_component.voice`, the robot type or the product. The prompt
files `450.mp3` and `306.mp3` and the model `humanseg.bin` are present.
Not known: whether `detect_node` on this model delivers person detections
for the algo bits used (`0x40`, `0x80`). Never seen in the saved logs.

Feature idea: "come here and clean" from a button or an automation; the
robot looks for a person and cleans around them.

### Fall-down detection toggle

`0x9C` toggle `0x34` → `SetFallDownDetectSwitch` (@0x78da20) only sets
bit `0x20` of the saved AI function mask (and stores `fall-down-detect`).
`manager_node` has no fall event handling and no link from it to
FindHuman; any alert would come from `detect_node` (not traced). AI
function mask bits seen: `0x02` stain, `0x08` find human, `0x20` fall-down.

## Carpet pass (state 21)

There is no "clean only the carpets" command. The state is entered:

- **Before a job**, when `CCleanCtrl::CheckForCarpetCleanTask` (@0x8f1350)
  finds that the vacuum/mop mode is 0 or 1 (mop-only logs `cur only mop
  mode, no need clean`) and `CMapHandler::IsNeedSweepCarpetFirst`
  (@0x86de50) is true for the rooms. Then `StartCarpetsClean` (@0x976800)
  runs first and the original job follows.
- **During a job**, when the planner reports CARPET_FOUND.

The switch is SETTING `0x5E` flag bit 0 (`carpet-setting-sweep-first`),
globally or per carpet (a carpet id in payload byte 2, when the frame is
long enough, goes to `SaveCarpetCleanStrategy`, @0x780e20). Valetudo's
`CARPET_FIRST` quirk writes the global flag.

The saved logs only show the check declining in mop-only mode. What
`planner.json` `debug.enable_carpet_clean: false` gates wasn't found.

## Stain clean (state 15)

Planner-initiated only: STAIN_FOUND → STAIN_CLEAN message → the running
task is paused → `StartStainClean` (@0x975e00). Follow-ups: go wash the
mop (STAIN_WASH), then a robot event `0xAA` with the finished stain list.
In Idle the message is ignored.

The switch is setting `stain-clean` (`_staincleanAction`, @0x790ba0: AI
function mask bit `0x02` plus the planner switch), which Valetudo's
`STAIN_CLEANING` quirk drives. Saved logs show it on at boot and no stain
ever found.

`0x9C` toggle `0x3E` ("stain detect", `HandleStainDetect`, @0x77e210) is a
different thing: in Idle it switches the motor controller to work mode
`0x0a` and opens or closes the laser. It looks like a sensor test mode.

## Target reminder (state 16)

The dock has no speaker, so it asks the robot to play prompt N
(`DataCallbacks::ProcStationAudioRequest`, @0x982410). With the target
reminder on, the robot then leaves the dock, drives to a chosen room and
repeats the prompt there (`StartTargetReminderer`, @0x976260).

Gates (`NeedStartTargetReminder`, @0x90aa80): switch on, room info
present, no task, no dock activity, not in DND, battery ≥ 20, and the
prompt id must be in a fixed set (rodata `0xb08010`): 327, 329, 331–337,
379.

- SETTING `0xA3` (@0x800740): `[0]` type, must be 0; `[1]` switch 0/1;
  `[2]` room id.
- QUERY `0x97` (@0x806360): `[0]` switch, `[1]` room id, `[2..5]` current
  target.

None of the ten prompt files exists in `/oem/sound` on the unit examined,
and its dock never sent an audio request in the saved logs. The setting
can be written, but nothing triggers it.

## Missed-area report

At the end of a job `_PrepareCleanRecord` (@0x799790) calls
`CPlannerNode::GetMissedCleaningInfos(TaskType)` (@0x976920; the planner
works from the contours of uncleaned regions, planner:0x6742a0). Result:
a count and up to 32 entries of `0x28` bytes:

| Offset | Field |
|---|---|
| `+0x00` | u64 timestamp |
| `+0x08` | u32 x |
| `+0x0c` | u32 y |
| `+0x10` | u32 area |
| `+0x14` | u32 zone id |
| `+0x18` | u32 reason |
| `+0x1c` | u32 severity |
| `+0x20` | u32 level |

Reason names (from a name table): `kReasonTypeNone`, `kSkipCleaning`,
`kClosedDoor`, `kClutters`, `kNarrowAreas`, `kNoGoZones`,
`kCarpetAvoidance`, `kThresholds`, `kOthers`. Their numeric order wasn't
confirmed.

`CIotMapChannel::PushCleanRecord` (@0x83d640) appends it to the clean
record as section `0x001D` (`_serializeMissedCleanInfo`, @0x837410):

```
u16 0x001D | u8 count | count × 21 bytes:
  u8 zone_id | u64 timestamp | u16 x | u16 (800 − y) | u16 area |
  u8 reason | u8 severity | u8 level | 3 zero bytes
```

Multi-byte fields are big-endian. An entry is written only when all of
its fields are non-zero. The record is pushed once per finished job over
the map channel; no MSmart query returns it. The saved logs show
`missed clean count:0, valid count:0` for every job.

`GetUncleanArea(TaskType)` (@0x9751b0) returns the area still to clean in
m². It feeds the battery budget for recharge-and-resume
(`ContinuousCleanAction::CalculateRequiredBattery`, @0x8f4f48).

## Two small handlers

- SETTING `0x08` (@0x800330): a stub that replies OK.
- SETTING `0x07` (@0x7fb300): with `[0]` = 1 it calls
  `CCentralController::SetFault(1, 0)` (@0x772c50) and sends no reply.
  Purpose not established.

## Open questions

- Does `0x04` only clean the square, or also something on the way? Is the
  third `PointCleanParam` field a pass count?
- Does `detect_node` report people on this model, so that find-human
  succeeds?
- Skip clean: exact meaning of tags 4, 5 and 6.
- Where does a client see the clean record (and section `0x1D`)? Valetudo
  talks MSmart; the map channel is a separate path.
