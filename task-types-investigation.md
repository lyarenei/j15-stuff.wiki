# Investigation: task types Valetudo doesn't start

**Status:** open (static analysis plus saved logs and a read-only check of
the robot's listening ports; the feature was not triggered). Addresses are
for `manager_node` unless prefixed `planner:`, for the builds in
[research-workflow](research-workflow#binaries-examined).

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
| Call clean + find human | SETTING `0xD0` cmd `0x0C`, or a local frame to TCP 12127 | yes, no gate found; camera person-detection probably works, never seen run |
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

### How an MSmart command reaches the handler

`_initHandlerMap` (@0x810f60) registers every handler unconditionally, so a
locally injected frame is handled like a cloud/app command. The frames
arrive on a plain TCP server inside `manager_node`:

- `CIotCommunicationHandler::Initialize` calls `CIotTransport::ServerInit(12127)`
  (@0x8210d0). Confirmed live: `manager_node` listens on `0.0.0.0:12127` and
  `iot_node` is connected to it as the client. iot_node only relays
  cloud/app MSmart frames into this socket, so a local program can open the
  same socket and inject one. (A map/argv channel is on 12108, data_node on
  12128; the command channel is 12127.)
- A frame is a single `len + 1` byte packet (`CIotTransport::_RecvDataParser`
  @0x8419d0, `_CheckSum` @0x8414f0):

  | index | field |
  |---|---|
  | 0 | `0xAA` head |
  | 1 | `len` (position of the checksum byte) |
  | 2..8 | MSmart header (not checked by the dispatcher) |
  | 9 | message type — `0x02` for the settings handlers |
  | 10, 11 | header (not checked) |
  | 12 | command, e.g. `0xD0` |
  | 13.. | payload (the TLV list) |
  | len | checksum = `(-sum(frame[1..len-1])) & 0xff` |

  `OnRecvIotFrame` (@0x810470) checks `frame[0]==0xAA`, reads the type at
  `[9]` and the command at `[12]`, formats `handle0x%02X_0x%02X` and looks it
  up. The other header bytes are not validated by the dispatcher.

### What the robot does (planner `FindHumanTask`, planner:0x6bc920)

The search is a **single in-place 360° spin**; the robot never drives while
searching.

1. From Idle, Pause or Station the robot enters state 18 (FindHuman); a
   running task is paused first. `CPlannerNode::StartFindHuman` (@0x9761d0).
2. `PlannerTask::IsStartOk` (planner:0x67d760) refuses (status 64) if the
   robot's cell is in a virtual wall, a no-go or a no-mop zone. There is **no
   dock check and no localisation check**: on the dock it would simply
   command a spin, and whether the motion layer refuses that is unknown.
3. The manager switches the AI masks (`SetAlgoMask`, `SetAIFunctionMask(8)`,
   `StartAccumulateLaser`) and restores them afterwards.
4. The robot turns left at `find_target_rotate_speed` (30°/s), ~13.5 s for a
   full turn, 15 s timeout. No retry counter: it keeps cycling
   rough-hit → wait until 360° has been used up.
5. Rough hit (camera, class 14): stop, 500 ms settle, status 62, wait up to
   1500 ms for an accurate point. Accurate point: turn to face the person at
   80°/s, status 63.
6. `GetHumanGrid` (planner:0x59bd60) returns the person's cell (y flipped for
   the app). **No valid flag**: on failure it returns the stale (0,0) origin,
   so the manager must rely on the status code, not the grid.
7. CALLCLEAN_START → state 19 → `StartCallToClean` (@0x976130):
   `CallToCleanTask` cleans one zone of ± `call_to_clean_radius_grids`
   (15 cells → ~1.55 m × 1.55 m) around the person, clipped to the map,
   edge-loop then zigzag, pass count = the third `PointCleanParam` field. It
   stashes and restores the global coverage layer, so the spot clean doesn't
   pollute the map's coverage.
8. Not found: `450.mp3`, stop. Clean failed: `306.mp3`. When done, the paused
   task resumes or the robot goes home.

Planner status codes to follow in the log
(`PlannerRuntime::SetCleanStatus - clean status %d ==> %d`): 61
FIND_HUMAN_START, 62 FIND_ROUGH_HUMAN, 63 FIND_HUMAN_WITH_SLAM, 64
FIND_HUMAN_FAILED, 65 CALL_TO_CLEAN_START, 66 CALL_TO_CLEAN_FINISH, 67
CALL_TO_CLEAN_FAILED. The only hard gate found is low battery.

### Does the camera actually find a person? (`detect_node`)

Probably yes on this build, but never confirmed by a log.

- The obstacle detector (`cod-detect.bin`, "yolov7-tiny_obstacle_18_falldown",
  19 classes) outputs **class 14 = human**. `humanseg.bin` doesn't detect
  people; it segments the person inside the detector's box so the laser can
  be matched to the legs. HumanSeg is created and initialises on **every
  boot** (log: "Human Segmentation creating, algo_mask is : 237"). No
  product, robot-type or capability gate was found.
- The manager drives the AI masks per status: 61 → algo `0x41`,
  `StartAccumulateLaser`, AI function mask 8 (find-human; keeps only class
  14); 62 → algo `0xC1`/`0x81` (turns HumanSeg on); 64 → restore. This
  matches what the planner and detect_node check.
- Rough-detection gate (planner `_isAiRectValid` @0x5b1a00): class 14, score
  ≥ **0.8**, box bottom in the lower 57 % of the image, bearing roughly
  straight ahead. The accurate position needs ≥ 160 matched LDS points on
  the person, more than 0.3 m away.
- Evidence the model emits people: `semantic.log` has thousands of `type:14`
  detections (max score 0.975, ~27 % ≥ 0.8) during normal jobs — real
  people or false positives, unknown.
- Against: the full chain (rough → segment → laser → navi point) has never
  run in any saved log, the score and bearing gates are strict, and the
  camera feed failed to open once ("vcm_ start_capture failed").

The robot's camera has a wide field of view, so framing a standing person is
not expected to be the limiting factor.

Feature idea: "come here and clean" from a button or an automation; the
robot looks for a person and cleans around them. A local tool that opens
`127.0.0.1:12127` and sends the `00 01 01 0C` frame would trigger it without
the cloud; a first test should start with the robot off the dock.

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
- How reliable is class-14 detection in practice (false-positive rate), and
  how does `FindHumanTask` behave when started on the dock (does the motion
  layer refuse the spin)? The detection chain looks present (class 14,
  HumanSeg loaded every boot) but has never run in a log.
- A byte-perfect crafted `0xD0` frame needs the MSmart header fields at
  indices 2–8, 10, 11, which the dispatcher ignores; the cleaner path is to
  capture one real frame from iot_node on `lo:12127`.
- Skip clean: exact meaning of tags 4, 5 and 6.
- Where does a client see the clean record (and section `0x1D`)? Valetudo
  talks MSmart; the map channel is a separate path.
