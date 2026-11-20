# Investigation: right mop pad doesn't lift

**Status:** open. One occurrence captured (see
[Captured occurrence](#captured-occurrence-lift-before-returning-to-the-dock)):
the controller's lift action timed out and the planner was still told the
raise had finished. Cause of the mechanical failure not known yet.

## Symptom

- Every now and then, the **right** mop pad stays on the floor when it should
  be lifted, typically while the robot travels between cleaning paths.
- Sometimes the pad **stops spinning** while it's stuck down.
- Not reproducible on demand.

"Right" in the symptom reports is the observer's right. In the firmware, `left`/`right` are
from the robot's point of view (as if you were riding on it, facing
forward). Confirm which side the firmware calls it before reading the logs.

## What we know

### Lifting is commanded together with stopping the spin

Every lift in the planner logs is the same sequence:

```
MopCommand::HandleMopUpDown - set motor action UP
MopCommand::SetMopSpeed - SetMopSpeed type=2 ... speed=0
MopCommand::SetTurnPlateRaise - use_direct_mop_lift_interface   (or "TurnPlateRaise 1")
MopCommand::SetMopLiftUpInplace - mopLiftUpInplace changed ->[1]
```

Lowering is `set motor action DOWN` followed by `mop_speed:200` and a spin
speed of 200.

**What this means:** a pad that stays down **and stops spinning** received
the lift command. The spin-stop half arrived and worked, but the pad didn't
physically rise. That points to the lift mechanism, or to the motor
controller failing to execute or check the lift. The planner's
decision-making looks fine. A pad that stays down **while still spinning**
would be a different bug: the planner never asked for a lift.

### State reporting from the motor controller

The planner receives per-side lift status and logs every change:

```
MotionData::_checkMopStatus - left_mop_lift_state:N
MotionData::_checkMopStatus - right_mop_lift_state:N
MopCommand::ProcMopStatus - left turnPlate status change A -> B
```

Values seen in the logs (meanings inferred, **not confirmed**):

| Value | Seen | Probable meaning |
|---|---|---|
| 0 | both sides, between actions | idle / no action in progress |
| 1 | both, right after a raise command | raising |
| 4 | both, after 1 | raise finished |
| 2 | both, after a lower command | lowering |
| 5 | both, after 2 | lower finished |
| 3 | **left only** (9×), after 1, followed by `is_mop_retract_up_action_finish:1` | unknown; appears in normal-looking flows |

These look like **action status**, not pad position. The left side usually
returns to 0 after finishing; the right side often stays at 4 or 5. So a
"0" doesn't mean "down".

`data_node` also logs per-side flags, which may be real position sensing:

```
[CHAIO] _procDataRelatedElectronicTask-cam_inout_status=0,mop_inout_status=1,left_mop_lift_up=0,right_mop_lift_up=1
```

### The planner's state translation tables

`planner_node` translates motor-controller enums to its own through
`std::unordered_map`s, built from static pair arrays. Read from
`planner_node` (sha256 `8a378562…c47669`):

| Map | Address | Entries (MCU → planner) |
|---|---|---|
| `MCU::MopLiftState` → `PlannerMopLiftState` | `0x81a1c0` | `0→0, 1→1, 2→2, 3→3, 4→4, 1→1, 5→5` |
| `MCU::MopStretchState` → `PlannerMopStretchState` | `0x81a1f8` | `0→0` … `12→12` |

- The lift table has **a duplicate `1→1`** (7 entries for 6 values).
  `unordered_map` ignores duplicates, so it's harmless. It may be a typo for
  an intended seventh value, but the logs contain no
  `left/right_mop_lift_state error=` lines, so the controller hasn't sent an
  unknown lift value in the logs we have.
- Unknown values are logged as `PlannerNode::_toPlannerMcuStatus -
  <field> error=<value>`.

### Side finding: unknown stretch state 13

The right pad also sits on an arm that swings out for edge cleaning (the
"stretch" or "expend" mechanism). The controller sometimes reports **stretch
state 13**, which the table doesn't contain. The planner then logs
`mop_stretch_state error=13` about 100 times in roughly a second.

- It happened 11 times in about five weeks of saved logs, out of about
  51 retractions, always during the 4 → 0 transition.
- In every logged case the arm then carried on normally (`0 → 11 → 12 → 6`).
- It also appeared in the one captured lift failure (below), inside an extra
  retract cycle that ran during the lift.
- Most likely a state from a newer controller firmware that the planner
  doesn't know about. **Probably unrelated** to the lift problem, but worth
  checking whether it coincides with a failure.

Observed stretch sequences (meanings unconfirmed):

```
set mop expend=3  →  0 → 5            (start extending?)
set mop expend=1  →  5 → 1 → 2        (extended?)
set mop expend=2  →  … → 4 → 0 → 11 → 12 → 6   (retract, then lock/lift?)
also seen: 6 → 8 → 9 → 10 → 4
```

`data_node` has a `mop_retract_lock_action` state machine for this arm
(`RightMopRetractLock`, `RightMopRetractLockAndUp`) with its own timeout
handling (`... Action Timeout Transit Stop`).

### Not a fault

`WFMotionFSM::react - mop fail, change to Circular` appears hundreds of times.
It's the wall-follow logic falling back when it can't use the edge-mopping
mode (`WFMopping::_enterStart - 01 cannot find special mop env`), not a
hardware failure.

## Captured occurrence: lift before returning to the dock

Captured once: at the start of a return to the dock the robot made the
clicking noise that goes with a failed lift. The robot was not being watched,
so which pad stayed down was not seen. Logs were collected a few minutes
later.
Times below are seconds from the `MopRetractLockUp` command.

### The normal sequence

The lift before docking is one `data_node` action, `MopRetractLockUp`
(`_sendMopRetractUpCmd`), run by the `mop_retract_lock_action` state machine:

| t (s) | Normal run |
|---|---|
| 0.0 | `MopRetractLockUp` received, `Transit RightMopRetractLockAndUp State` |
| 0.3 | `right mop retract in place:0->1`, `mop_inout_status=1` (stays 1) |
| 0.3–2.8 | stretch state `4 → 11 → 12 → 6` |
| 2.8 | `RightMopRetractLockAndUp State Transit MopUp` |
| 4.2 | `right_mop_lift_up=1` |
| 5.8 | `MopUp State Transit Stop`, `publish manager action result` (always 3.0 s after entering `MopUp`) |
| 6.2 | `left_mop_lift_up=1,right_mop_lift_up=1`, no further changes |

12 of the 13 `MopUp` runs in the saved logs look like this. Across 30 logged
raises, the planner saw `turnPlate status change 1 -> 4` (or `1 -> 3`) within
0.1–3.1 s.

### The failed run

| t (s) | Failed run |
|---|---|
| 0.0 | `MopRetractLockUp` received |
| 1.3 | `right mop retract in place:0->1` |
| 2.3 | `right mop retract in place:1->0`, `mop_inout_status=0`: the arm lost its retracted position before the lift started |
| 2.8 | `Transit MopUp` anyway; stretch state `12 → 6` |
| 3.0 | planner: `set motor action UP`, both `turnPlate status change 0 -> 1` |
| 4.6 | stretch state `6 → 8`: the controller starts another retract cycle during the lift |
| 4.9–14.3 | `left_mop_lift_up` and `right_mop_lift_up` toggle about every 200 ms (52 changes; in a normal run each changes once). From 6.1 s on the pattern is a steady 0.6 s cycle, `1,1 → 1,0 → 0,0`, about 11 times; in the last 1.5 s only the left flag still toggles |
| 6.0 | planner: `is_mop_retract_up_action_finish:1` (3 s after its own command, although nothing had finished) |
| 8.8 | `MopUp State Timeout Transit Stop`, `mop up action timeout` (6.0 s after entering `MopUp`) |
| 9.7–11.2 | stretch state `8 → 9 → 10 → 4`, then the `mop_stretch_state error=13` burst (about 90 lines), `4 → 0` |
| 11.3 | `right mop retract in place:0->1` |
| 12.2–13.7 | stretch state `0 → 11 → 12 → 6` |
| 13.9 | planner: `left turnPlate status change 1 -> 4`, then `4 -> 0` |
| 14.2 | planner: `right turnPlate status change 1 -> 4`, then `4 -> 0` |
| 14.3 | last flag line: `left_mop_lift_up=0,right_mop_lift_up=1`; no change in the following minutes |

Both raises took 11.1 s and 11.4 s on the planner side.

### What it tells us

- **The raise was commanded.** The planner did its part; no planner error
  apart from the state-13 burst.
- **`data_node` detects the failure** (`mop up action timeout`), but nothing
  acts on it: no retry, no error to the planner or the app. This is the only
  `MopUp` timeout in the saved logs. One `RightMopRetractLock Action Timeout`
  (retract without lift) also exists; the arm reported in place half a second
  before that timeout fired.
- **The controller still reports "raise finished" (`4`) for both sides**, so
  `left/right_mop_lift_state` can't be used to detect a pad left down.
- **`left_mop_lift_up` / `right_mop_lift_up` look like real position
  feedback.** They ended at `left=0, right=1`, where a normal run ends at
  `1, 1`. Inferred: the pad on the firmware's left (robot's point of view)
  stayed down. Not confirmed by eye: only the noise was heard.
- **The stretch arm is involved.** The retract-in-place signal dropped right
  before the lift, the controller re-ran a retract cycle
  (`6 → 8 → 9 → 10 → 4`) while lifting, and state 13 appeared in that cycle.
  Inferred: the rapid toggling of both lift flags is the lift mechanism
  cycling or slipping, which would match the clicking noise.
- A watcher is possible in principle: `mop up action timeout`, or lift flags
  not ending at `1, 1` after a `MopUp`, mark the failure. Whether re-sending
  the lift command clears it is untested.

## How the planner decides a raise is finished

Read from `planner_node` (sha256 `8a378562…c47669`) with Ghidra, to see
whether the planner could detect and retry a failed lift. Static only.

| Function | Address | What it does |
|---|---|---|
| `MopCommand::SendMopCommandToMcu` | `0x77e150` | Called with every MCU status. Debounces the requested `MotorAction`, sends it through `_sendMopCommand`, then always calls `ProcMopStatus`. |
| `MopCommand::_sendMopCommand` | `0x77de80` | Calls `HandleMopUpDown`; a forced send first sets `this+0x68` to `-1`. |
| `MopCommand::HandleMopUpDown` | `0x77dcd0` | Acts only on actions 4 (UP) and 5 (DOWN), and only when `(action == 4) != this+0x68`, so the same direction is not sent twice. UP calls `SetTurnPlateRaise(true)`. |
| `MopCommand::ProcMopStatus` | `0x77d9a0` | Logs the `turnPlate status change` lines and stores the per-side states at `this+0x80` / `+0x84`, stretch state at `+0x88`. |
| `MopCommand::SetMopLiftUpInplace(state, state)` | `0x77d8f0` | A side counts as raised once its state is 3 or 4 (`this+0xc8` left, `+0xc9` right). When both are set, `mopLiftUpInplace` becomes 1. |
| `MopCommand::_isCombineActionFinished` | `0x77df60` | For combine action 1, waits for the status field at `PlannerMcuStatus+0x7c`. For combine action 6, sets `mopLiftUpInplace` to 1 once 3000 ms have passed since `this+0xa0`. |
| `PlannerNode::_toPlannerMcuStatus` | `0x5b3d..` (xref at `0x5b41a8`) | Copies `MCUStatus+0x100/+0x104/+0x108/+0x10c/+0x110` to `PlannerMcuStatus+0x70/+0x74/+0x78/+0x7c/+0x80`: left lift state, right lift state, stretch state, and two more ints. |

What this means:

- **The planner never verifies a raise.** "Finished" is either the
  controller's action state (3 or 4) or a fixed 3 s timer. There is no
  timeout, no error path and no retry. This explains
  `is_mop_retract_up_action_finish:1` exactly 3.0 s after the command in the
  failed run.
- **No real position feedback was found on the planner side.** The planner
  gets the per-side action states (0–5) and the stretch state. The
  `left_mop_lift_up` / `right_mop_lift_up` flags are logged by `data_node`
  from its chassis IO; neither `planner_node` nor `libmotion.so` has a string
  for them. Whether they sit in an unnamed `MCUStatus` field is not known.
- **In the failed run the planner saw nothing wrong except timing:** both
  sides stayed in state 1 for 11 s (normal 0.1–3.1 s), then reported 4.
- **A planner-side retry is possible only as a timing rule**, for example
  "state still 1 some seconds after UP: force-send UP again". It needs new
  code in a code cave, hooked into `SendMopCommandToMcu`, and a forced send to
  get past the same-direction guard at `this+0x68`. Not written, not tested.
- **`data_node` has the `mop up action timeout` transition and logs the real
  flags.** See the next section for what it does with them.
- `MotionData::_checkMopStatus`, `WallFollowMotion::_set_mop_lift` and
  `P2PNaviMotion::_set_mop_lift` (the code that decides *when* to lift) are
  in `libmotion.so`, not in `planner_node`.

## How `data_node` handles the lift

Read from `data_node` (sha256 `18cdaf1f…f355c58e`) with Ghidra, to see
whether its `MopUp` timeout could be turned into a retry. Static only. The
binary has symbols.

| Function | Address | What it does |
|---|---|---|
| `ActuatorsManagerMA::_mopRetractLockRunonce` | `0x7a2d50` | Builds a `RunOnceEvent` (boot time in ms at `+0`, right retract finished at `+8`, right up finished at `+9`, left up finished at `+10`) and passes it to the current state of the `mop_retract_lock_action` state machine (tinyfsm). |
| `MopUp::entry` | `0x7ac310` | `SetLeftTurnplateSpeed(0, 0)`, then `MotorDevice::SetMopLiftModuleRaise(true)`. The raise is sent once. |
| `MopUp::react(RunOnceEvent)` | `0x7acdb0` | Stores the first event time at `this+8`. Both "up finished" flags set: restore the mop speed, log `MopUp State Transit Stop`, go to `Stop`. Otherwise, once more than 6000 ms (`0x1771`) have passed: set `this+0x12`, log `MopUp State Timeout Transit Stop`, go to `Stop`. |
| `MopUp::exit` | `0x7abd40` | Publishes `mop_retract_up_action_state` 1 (done) or 2 (timeout, from `this+0x12`). |
| `ChassisDevice::MopUpStateCallBack` | `0x64e650` | Sets the "up finished" flags (`ChassisDevice+0x623` left, `+0x624` right) when the controller's lift state for that side is 3 or 4. The flags are sticky here. |
| `MotorDevice::SetMopLiftModuleRaise` | `0x6ad450` | Writes a `MotorSetValue` of type 5 with the bool as value. |
| `ProtocolV3::_procDataRelatedElectronicTask` | `0x6ff870` | Parses the chassis IO frame. Byte `0x14`: bit 0 `cam_inout_status`, bit 1 `mop_inout_status`, bit 2 `left_mop_lift_up`, bit 3 `right_mop_lift_up`. Only bit 1 is stored and published (`MopRetractInPlace`). Bits 2 and 3 go to the log line and nowhere else. The last raw byte is kept in the global at `0x931e1a`. |

What this means:

- **`data_node` does not verify a raise either.** Its "up finished" is the
  controller's lift state 3 or 4, the same signal the planner uses. The lift
  flags are read from the frame only to be logged.
- **The timeout has no consequence.** It publishes action state 2 and writes
  the log line. Nothing is re-sent and the state machine goes to `Stop` as
  after a good lift.
- **The raise loop is in the motor controller.** In the failed run the lift
  flags cycled with a 0.6 s period for about 7 s after the single raise
  command, then both sides reported state 4. Inferred: the controller keeps
  driving the lift until the flags say "up" or its own time limit (about 11 s)
  runs out, and reports 4 in both cases. The clicking would be those repeated
  attempts. The controller firmware is not in the dumps (only the
  `midea_mcu_usb_ota` updater), so this cannot be checked statically.
- **The `MopUp` state only runs for `MopRetractLockUp`** (13 runs in the saved
  logs). The other raises are sent by the planner directly.
- **A retry patch is possible here.** `MopUp::react` could check bits 2 and 3
  of the byte at `0x931e1a` when the controller reports "finished" (but see
  the manual test below: the bits are not a usable trigger), clear the
  sticky flags (`SetLeftMopUpFinishedState` `0x64fb90`,
  `SetRightMopUpFinishedState` `0x64fb10`) and call `MopUp::entry` again, once.
  The timeout branch has room for a few instructions; more needs a code cave.
  Not written, not tested.
- **Open, and decisive:** whether the controller acts on a second raise
  command while it reports state 4, and whether another attempt gets the pad
  up after about 11 failed cycles. Neither can be answered from the binaries.

## Sending the raise by hand

To test whether the controller acts on a second raise, the request can be
sent without the planner. Verified on the robot unless marked otherwise.

- **Topic:** `mcu-request-set-mop-lift-module-raise`, nanomsg REQ/REP on
  `ipc:///tmp/<topic>`, served by `data_node`
  (`MCUNanoStub::_mcuSetMopLiftModuleRaiseCallback`, `0x78e590`).
- **Request:** 8 bytes. Byte 0 is raise (1) or lower (0), bytes 4–7 are the
  caller's service id (little-endian int). **Reply:** 4-byte int, 0 or -1.
- **Control id check:** `DataCore::SetMopLiftModuleRaise(ServiceId, bool)`
  (`0x5f7b20`) accepts the request when no control id is set
  (`DataCore+0x318` is 0) or when it equals the caller's id. With the robot
  idle on the dock the control id was 2: id 0 was refused
  (`SetMopLiftModuleRaise-Control id is illegal:2`, reply `ff ff ff ff`),
  id 2 was accepted (reply 0).
- **What an accepted request does:** `data_node` logs
  `_sendMotorSpeed-send motor cmd:motor=10,driver_type=5,fault_level=0,drive_val=<0|1>`.
- **Sender:** `mass_request_create(topic, "ipc")`,
  `mass_request_set_timeout(req, ms)`,
  `mass_request_sync(req, data, len, reply, &reply_len)` from
  `libsample_plugin.so`, loaded with `dlopen` as `camstream` does. The robot
  has no `nanocat`.
- **Result on the dock: inconclusive.** Lower and raise were both accepted
  and forwarded to the controller, but neither changed `left_mop_lift_up` /
  `right_mop_lift_up` and nothing else was logged. Either the controller
  ignores lift requests while docked, or the pads did not need to move. The
  flags are only logged on change, so their value at that moment is unknown.
- **Off the dock, robot idle:** the same requests work.

  | Request | What followed |
  |---|---|
  | lower | flags `0,0` after 0.6 s; planner lift states on both sides `2 → 5 → 0` within 2.1 s |
  | raise | lift state `1`; flags `1,1` after 2.1 s, then `1,0` 0.4 s later |
  | (pads pushed upwards by hand) | flags went `1,1`, then `1,0` again |
  | raise again | flags `0,1` after 0.16 s and `0,0` after 0.36 s; `0,1 / 0,0` twice more 4.8–6.4 s after the request; then stable `0,0` |

- **The controller reacts to a repeated raise.** The flags changed within
  0.2 s of the second request.
- **The lift flags are not a "pad is up" signal.** Seen on the robot after
  the repeated raise: both pads lifted, the right one sitting slightly lower
  than the left, flags `0,0`. Touching the pads by hand changed the flags. A
  raise during a job ends at `1,1`. What the flags measure is open; they
  cannot be used as a retry trigger as they are.
- **The right pad resting lower than the left** after a normal raise fits
  the symptom this page started with.
- **Open:** the controller's lift states for the two raises. Only
  `left_mop_lift_state:1` reached the planner log.

- **Seen by hand with the pads raised:** the right spindle is clean and
  turns as freely as the left one. The right pad rests lower than the left
  but is clear of the floor. The left pad, although higher, can still be
  pushed further up by hand, so a raised pad is not held against its upper
  stop.
- **The lift flags mark the upper end of the travel.** Pushing the raised
  pads upwards by hand set the flags to `1,1`; they dropped back when the
  pads were released. So `0,0` with both pads raised and at rest is normal,
  and `1,1` right after a raise during a job is the pad having just been
  driven to the top. A flag at 0 does not mean the pad is down.

## Next steps

0. **At the next occurrence**, also note which pad is down, as seen from
   behind the robot looking forward, and whether the side arm is fully
   tucked in.
1. **Mechanical checks (cheap).** Remove the right pad and holder; look for
   hair around the spindle and dirt in the lift mechanism.
2. **Swap test.** If the pads or holders fit either side, swap them. A
   fault that moves with the pad means pad or holder; a fault that stays on
   the right means the lift mechanism.
3. **Catch the next occurrence.** Before rebooting, note the time and what
   the robot was doing, then run:
   ```sh
   ./install.sh collect-logs <robot-ip> [ssh options]
   tools/mop-timeline.py j15-logs-*.tar --around "MMDD HH:MM" --window 3
   ```
4. **Questions to answer from those logs:**
   - Was the raise commanded (`set motor action UP`, `speed=0`)?
   - Did the controller report the raise as finished for that side
     (`..._mop_lift_state:4`) even though the pad stayed down? If yes, it
     has no reliable way to detect the failure. A software workaround (a
     watcher that retries the lift) would be the only option, and only if a
     usable feedback signal exists (check `right_mop_lift_up` in `data_node`).
   - Or did it report something else (3? a timeout? an unknown value)? Then
     the planner may be ignoring a real failure, which could be fixable.
   - Did a `mop_stretch_state error=13` burst happen at the same time?

## Where things are

| What | Where |
|---|---|
| Planner logs | `/userdata/logs/app/planner/planner.*.log[.gz]` (RAM, lost at reboot) |
| Data logs | `/userdata/logs/app/data/data.*.log[.gz]` |
| Timeline tool | [`tools/mop-timeline.py`](https://github.com/lyarenei/j15-stuff/blob/master/tools/mop-timeline.py) |
| Mop commands to MCU (IPC topics) | `mcu-request-set-mop-lift-module-raise`, `mcu-request-set-mop-motor-action`, `mcu-request-set-mop-speed`, `mcu-request-set-mop-control-right`, `mcu-request-set-turnplate-speed` |
| Relevant classes | `planner_node`: `MopCommand`, `MotionData::_checkMopStatus`, `PlannerNode::_toPlannerMcuStatus`, `PNPNaviMotion::_set_mop_lift`; `data_node`: `mop_retract_lock_action::*`, `device_node::MopInOutState` |
