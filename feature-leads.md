# Feature leads

Firmware features that Valetudo's Midea driver doesn't expose, found by
static analysis of the dumped `/usr/navi` binaries and saved logs. None of
these have been tried on the robot yet. Addresses are for the builds in
[research-workflow](research-workflow#binaries-examined).

MSmart frame offsets below are `CIotFrame::GetUINT8Value(n)` indices: the
command's payload starts at index 13 (`payload[0]`), the same as zone
cleaning `0x05` (@0x80d2a0).

## Go to point (SETTING `0x04`)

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

Valetudo core has `GoToLocationCapability` (map UI "Go to"), but no Midea
robot registers it. A Valetudo patch could implement it with the zone
coordinate conversion.

Not known: which WorkStatus the robot reports while moving (likely
`Cleaning` or `Cruising`), whether it needs to be undocked first, and what
it does on arrival.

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
`http`, `https` and `pipe` protocols, so a URL may work as well
(untested). The log line `url_type is not file` suggests a second, stream
type. There is also a TCP server on `127.0.0.1:8081` (`mg_init`).

Feature ideas:
- custom notifications (for example `tankwatch` saying "clean tank low"),
  or a Home Assistant TTS target;
- voice packs: prompts are plain `/oem/sound/<N>.mp3` files on the writable
  `/oem` (144 files in `/oem/sound`, 136 English prompts in `/usr/sound/english`). Valetudo core has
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
