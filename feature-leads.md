# Feature leads

Firmware features that Valetudo's Midea driver doesn't expose, found by
static analysis of the dumped `/usr/navi` binaries and saved logs. None of
these have been tried on the robot yet, except the `chassis.ui_led` config
switch, which only dims the main button (see
[ui-leds-investigation](ui-leds-investigation#test-chassisui_led-false)).
Addresses are for the builds in
[research-workflow](research-workflow#binaries-examined).

MSmart frame offsets below are `CIotFrame::GetUINT8Value(n)` indices: the
command's payload starts at index 13 (`payload[0]`), the same as zone
cleaning `0x05` (@0x80d2a0).

## Point clean, named "go to point" (SETTING `0x04`)

`CIotCommunicationHandler::handleIotMsg0x02_0x04` (@0x7fd020):

| Payload | Field |
|---|---|
| `[0..1]` | x, u16le |
| `[2..3]` | y, u16le |

It calls `CCentralController::StartGoToPoint(x, y)` (@0x775dc0), which
logs `[GoToPoint]: transfer point (%d, %d) to world point (%f,%f)` and hands
the point to `CCleanCtrl::SetTaskProcess`. The reply is always OK
(`RespIotCmd(2, 0x04, 0)`), with no range check. The coordinates are
presumably the same map-pixel space as zone cleaning (zone limit 800).

Despite the name, this starts a **point clean**: the robot drives to the
point and cleans a 1 m × 1 m square around it
([task-types-investigation](task-types-investigation#point-clean-setting-0x04)).
The firmware has no drive-only "go to" behind this command, so it doesn't
fit Valetudo's `GoToLocationCapability`. It would fit a "spot clean here"
action on the map.

## Call clean, skip clean and other task types

SETTING `0xD0` carries a small TLV command set from the voice assistant
that works without one: start a clean, **call clean** (the robot turns in
place until the camera finds a person, then cleans about 1.5 m × 1.5 m
around them) and skip the current zone. Local clean (robot key only), the
carpet and stain passes, the target reminder and the missed-area report
are traced on the same page:
[task-types-investigation](task-types-investigation).

## Patrol with photos (SETTING `0x09`, `0x2E`)

`handleIotMsg0x02_0x09` (@0x7fd150) starts `StartSpecialCruiseView`:

| Payload | Field |
|---|---|
| header index 11, bit `0x10` | message source: set → 5, clear → 2 |
| `[0]` | point count, 1–20 (otherwise error reply) |
| then per point, 5 bytes | `[idx u8][x u16le][y u16le]` |

`0x2E` (`handleIotMsg0x02_0x2E`, @0x8003b0, calls `SetCruisePoints`)
stores a point list per map (`CMapHandler::SetCruisePointsExt`, files
`cruise_point` / `backup_cruise_point`). `CruiseHandler::GenerateCruisePoints`
can also generate points per room by itself.

At each point the robot takes a photo:
`/userdata/logs/photo/%d_%d_%d_%d.jpg` (an `_enc.jpg` variant exists) and
`CruiseImageReport` pushes it to the cloud (`PushCruiseImage`: image path,
room, time, index, degree). Status: WorkStatus 16 `Cruising` / 17
`CruisePause` (Valetudo maps both already).

Feature idea: a "patrol" view in Valetudo (pick points or rooms, start,
show the photos). Pairs with `camstream`. `persistlog` deliberately never
copies `photo/`.

## Camera snapshot / clip (SETTING `0x0A`)

`handleIotMsg0x02_0x0A` (@0x7fd3c0) reads `payload[0]` and `payload[1]` and calls
`CCentralController::StartSnapOrRecord(u8, u8)` → `SnapRecord::Start`.
Output: photos as above, clips as `/userdata/logs/video/%d_%d_%d_%d.mp4`
(`enc_flag` is logged, so files may be encrypted). Argument meaning not
decoded. `video_node`'s ubus `grap_pic` is already a simpler way to take a
snapshot (see [firmware-internals](firmware-internals#mediaenginecontrol-from-video_node)).

## Robot as a speaker (`audio_node`)

`audio_node` is an ffplay-based player with a ubus interface on
`/tmp/ubus.sock`:

| Object | Methods |
|---|---|
| `audio.player.play` | `play_format`, `play_unformat` (args `url`, `url_type`, `channel`) |
| `audio.player.control` | `stop_all`, `stop`, `resume`, `set_volume`, `start_dump`, `stop_dump` |
| `audio.player.query` | `get_all`, `get_volume`, `get_player` |

The firmware plays prompts as `play_format` with `/oem/sound/<N>.mp3`
(seen in the audio log for `408.mp3`). The ffmpeg build includes the
`http`, `https` and `pipe` protocols. There is also a TCP server on
`127.0.0.1:8081` (`mg_init`).

The vendor's own wrapper, `/usr/bin/audio_hook.sh`, shows the argument
sets, including playback of a network URL (untested):

```sh
# play_mp3 <file>
ubus -s /tmp/ubus.sock -t 2 call audio.player.play play_format \
  '{"cli_type":"normal","url":"/oem/sound/408.mp3","url_type":"file","format":"mp3"}'
# play_tts <url>
ubus -s /tmp/ubus.sock -t 2 call audio.player.play play_format \
  '{"cli_type":"tts","url":"http://…","url_type":"network","format":"wav"}'
# others: control stop_all / stop {"id":N}, query get_all / get_player {"id":N},
# and: ubus send play.event '{"path":"…","policy":"…"}'
```

`audio_node` also has the format name `pcm`. Nothing in the image calls
the script.

Feature ideas:
- custom notifications (for example `tankwatch` saying "clean tank low"),
  or a Home Assistant TTS target;
- voice packs: prompts are plain `/oem/sound/<N>.mp3` files on the writable
  `/oem` (144 files in `/oem/sound`). The read-only image carries five sets
  under `/usr/sound`: `english`, `japan`, `korea`, `korea_cuckoo` (136 files
  each) and `china` (157), plus 8 shared files in `common`;
  `product_diff.ini` selects one with `DEFAULT_SOUND_TYPE`. Valetudo core has
  `VoicePackManagementCapability`, unused by Midea. A bind mount over
  `/oem/sound` would be reversible. MSmart `0x9E` already plays
  `/oem/sound/N.mp3` by number.

## Battery health (`data_node`)

`data_node` logs the battery gauge about every 16 minutes:

```
[BATD] _batteryChipCallBack-voltage=16554,current=-3,remain cmAh=4989,
full cmAh=4940,temperature=28,soc=100,soh=100,total chg soc=2702,next correct soc=500
```

`soh` (state of health), full charge capacity, temperature and the
cumulative charged percentage (`total chg soc`, 2702 ≈ 27 full cycles) are
not shown anywhere in Valetudo. A small `batterywatch`, built like
`tankwatch`, could track capacity and SoH over time. Units of `cmAh` not
confirmed (values look like mAh). Saved logs only cover the robot on the
dock (temperature 26–28 °C, current −137 to 0).

## AI recognition extras (`detect_node`)

- `recognition2_node.json` names two models that aren't in `/usr/navi`:
  `test-segment.bin` and `stains-carpet-segment.bin`. Stain detection on
  this unit therefore can't use the camera segmenter; the code also has an
  "Indemind" dirt sensor path (`IndemindDirtyPoints` from the MCU,
  `SetHasIndemindSensor`).
- `SetAlgoMask` is switched between `0` (idle) and `268435327`
  (`0x0FFFFF7F`, bit 7 clear) at job start/stop. The bit meanings weren't
  decoded. Startup logs: human segmentation and AI upload are created, tag
  (bridge/threshold) detection is not.
- `room_classify.bin` classifies room type and floor type into
  `semantic_slam_node` (`set_room_info - Classify rooms succesfully`). It
  could suggest room names.
- AI upload (`/userdata/ai_data/{images,rects,imu}`, capped at 150 images,
  50 rects, 30 IMU files) is a training-data pipeline gated by a cloud
  setting (`needUpload`, `upload_settings.json`). With the dummycloud it
  stays off; not useful as a feature.

## Developer tools shipped in the image

### AI detection recorder (`detect_recorder_node`)

`/usr/navi/detect_recorder_node` subscribes to the `recognition2-publish-*`
topics, draws each detection's rectangle on the frame (`cv::rectangle`),
writes it as `imgs/<name>.jpg` relative to its working directory
(`cv::imwrite`) and prints `rect: [...] score: ...`. The vendor's
`test_recognition2.sh` starts it as `mkdir imgs & ./detect_recorder_node`
next to `detect_node`. `segment_recorder_node` is the same for the
segmentation models and writes `ori.jpg`/`map.jpg` with the contours.

Feature idea: an obstacle photo log (every detection with its frame), with
no new code on the robot. Not tried: whether it runs beside the normal
nodes, how fast it fills the disk, and the file naming.

### Topic bridge over TCP (`monitor_node`)

`/usr/navi/monitor_node` is a nanomsg ↔ ROS bridge (`Nano2RosBridgeStub`,
`Nano2RosBridgeProxy`) for a desktop tool. It binds TCP ports
`*:41001`–`*:41007`, knows about 270 IPC topic names (`mcu-*`,
`manager-*`, `planner-*`, `slam-2d-*`, `recognition2-*`), publishes AI
objects, segment contours and navigation points over TCP, and accepts
`monitor-request-send-motion-cmd`, `-send-path-cmd`, `-send-path-ros-cmd`
and `-send-region-update`.

It also contains a set of command words that look like a debug console
for single IPC requests: `goto`, `rotate`, `wheelspeed`, `wallfollowing`,
`workmode`, `motorswitch`, `brushmotor`, `cleanmotor`, `waterbump`,
`turnplate`, `laseron`/`laseroff`, `linelidaron`/`linelidaroff`,
`savemap`, `initmap`, `imutest`, `resetgyro`, `calibrategyro`,
`levelcaligyro`, `setmcucommand`, `stopmcu`, `synctimestamp`, `entererp`,
`exiterp`, `lowpower`, `shell`. How they are entered (stdin, a socket, the
`planner-request-monitor-test` topic) wasn't traced. Only the factory start script
(`start-dushu-fact`) launches it; `planner.json` has
`functional_component.monitor: false` and `monitor_map_type: 1`.

Feature idea: live telemetry (pose, map, AI objects, sensor data) on a
computer without writing a subscriber for the robot. The wire format on
the TCP ports isn't known, and motion commands from the network are a
safety concern, so it would need a firewall rule.

## Missed-area reasons

At the end of a job the planner lists areas it didn't clean, each with a
position, size and reason (closed door, clutter, narrow area, no-go zone,
carpet avoidance, threshold, skipped). The list is pushed inside the clean
record and can't be requested; in the saved logs it is always empty.
Layout in
[task-types-investigation](task-types-investigation#missed-area-report).

## Room and floor classification

`semantic_slam_node` classifies each room with `room_classify.bin` and
logs the result:

```
set_room_info - Room id:1, classify room type: 1
set_room_info - Room id:1, classify floor type: 2
```

Most rooms in the saved logs get `No classify room type`; a few get a
value. The floor-type values seen (2, 3) fit the ground-material enum
Valetudo uses for segments (2 wood, 3 tile). The room-type numbers haven't
been mapped to names (the manager has the names: `BEDROOM`, `KITCHEN`,
`LIVINGROOM`, `BATHROOM`, `CORRIDOR`, `DININGROOM`, `BALCONY`,
`ENTRANCE`).

Feature idea: suggest room names and floor material from the robot's own
classification instead of typing them in.

## Sensors available as plain Linux devices

| Device | What |
|---|---|
| `/dev/input/by-path/platform-dustbox-change-event` | dust bin in place (key `0x12`); data_node logs `Dustbox in place:%d->%d` |
| `…platform-left-disk-rag-event`, `…right-disk-rag-event` | mop pad fitted, left (key `0x10`) and right (`0x11`) |
| `…platform-upper-station-detect-event` | key `0x13` |
| `…platform-roller-brush-rise-detect-event` | roller brush lift |
| `…platform-ir-*-event`, `/dev/lirc0`–`3` | IR receivers, see [ir-remote-investigation](ir-remote-investigation) |
| `/sys/class/midea/{lds_power,lls_power,line_laser_power,audio_pa_power,motor_cooling_fan,battery_cooling_fan,voice_board,water_in,water_out}` | power switches (`midea_gpio` driver) |

A daemon can read the input devices without touching a firmware binary,
for example to count how often the dust bin is taken out.

## Job statistics

With `planner.json` `functional_component.tasks_info_log: true` (shipped
value), the planner appends a block per job to
`/userdata/logs/app/planner/tasks_info_log.txt`: battery at start and end,
task type, total time, and the time split between zigzag, wall following,
moving between zones and exploring, plus CPU and memory averages.
[persistent-logs](persistent-logs) already keeps the file. It could feed a
job history that Valetudo doesn't have.

## Tunables in plain JSON

These are read at node start, so a bind-mounted copy changes them without
a binary patch (see [modifying-firmware](modifying-firmware)). Only
`chassis.ui_led` was tried; the others were not.

| File | Keys | Shipped values |
|---|---|---|
| `data-V15Overseas.json` | `chassis.suction.sweep_mop` | quiet 180, soft 240, standard 450, strong 585, max 1500 |
| | `chassis.suction.only_sweep` | 240, 450, 585, 900, 1500 |
| | `chassis.side_brush`, `chassis.brush` | 4–20 and 11.9–20 per level |
| | `chassis.water_bump_cycle_time` | slow 18, standard 12, fast 8 (with `work_time` 0.5) |
| | `chassis.ui_led`, `chassis.led_display.*` | `ui_led` false only dims the main button; see [ui-leds-investigation](ui-leds-investigation) |
| `manager.json` | `MopCleanSetting.MopClean.*`, `StationClean.*`, `FirstMopWetout.*` | per-step times of the mop wash and dock self-clean |
| | `MopCleanSetting.MopHotDry.Temperature*Time` | drying time by ambient temperature: 12600 s below 10 °C down to 7200 s at 30–40 °C |
| | `PetModeCleanParam.*` | `FanSpeed` 3, `WaterSpeed` 3, `MopWashStandFreq` 10 |
| | `RobotSetting.StatusUpIntervalQuick/Slow` | 30 / 600 |
| `planner.json` | `basic_move.manual_forward_speed`, `manual_backward_speed`, `manual_angular_speed` | 250, −80, 853 |
| | `stain_clean.*`, `semantic_clean.call_to_clean_*` | stain passes 2, call-to-clean radius 15 grids |
| | `debug.enable_carpet_clean` | false |

## LEDs, IR remote, standby

Analysed on their own pages:

- [ui-leds-investigation](ui-leds-investigation): the LED requests, the
  state table, the `chassis.ui_led` test (the switch alone doesn't turn the
  LEDs off) and other ways to switch them off.
- [ir-remote-investigation](ir-remote-investigation): the IR receivers are
  standard rc-core devices; the firmware's own remote handling is
  showroom-only.
- [standby-and-charging-investigation](standby-and-charging-investigation):
  the standby mode that is already active, and why "charge protect" is a
  thermal interlock.

## Other

- `behavior_tree_xml/manager/station/collect_dust_tree.xml` is the only
  behaviour tree shipped (auto-empty sequence: close charge MOSFET with 6
  retries, pump dirty water, back move, open dust collection). A
  bind-mounted copy could change the dust-collection sequence without a
  binary patch. Whether `manager_node` reads other trees from this
  directory wasn't checked.
- `voice_node` (AISpeech "xiao mei" wake word, offline grammar) is only
  started for the Chinese `MD-DUSHU-MA-RB-00` type; its resources under
  `/oem/res` aren't on this unit (no `/oem/res` in the file list).
- `/usr/bin/track` is the process watchdog that restarts nodes and writes
  `/userdata/logs/system/`.
