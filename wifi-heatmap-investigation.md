# Investigation: Wi-Fi coverage heatmap

**Status:** open. Implemented as `wifimap` (usage in the
[wifimap guide](https://github.com/lyarenei/j15-stuff/blob/master/docs/wifimap.md)).
The recorder runs under the robot's busybox and the coordinate fit holds; not
yet run during a real cleaning job.

## Goal

Record the Wi-Fi signal strength the robot sees while it cleans, together
with its position, and draw it over the Valetudo map as a coverage heatmap.

## Summary

- **Signal:** `/proc/net/wireless` has the current link level of `wlan0` in
  dBm. Reading it costs nothing and needs no extra tools. `iw dev wlan0 link`
  gives the same value plus the BSSID, frequency and TX bitrate. The radio is
  an RTL8723DS, so the map covers **2.4 GHz only**.
- **Position:** the planner logs `UpdatePose - BodyPose x, y, theta` about
  **2.7 times a second while the robot moves**: x and y in **millimetres** in
  the SLAM frame (origin at the dock), theta in **degrees**. It matches the
  metre-based `slam pose` / `dwa ... pose(...)` lines (see below), so the
  planner-to-Valetudo fit from
  [obstacle-avoidance-investigation](obstacle-avoidance-investigation#planner-coordinates-on-the-valetudo-map)
  applies after dividing by 1000.
- The line stops while the robot stands still. The longest gap in a job log
  (219 s) was the robot backing into the dock for a mop wash, so a gap means
  "same place", not lost data.
- Planner logs rotate every 10–15 minutes and are gzipped into the 30 MB
  RAM-backed `/userdata/logs`, so they don't last. A recorder has to follow
  `planner.INFO` live (as `tankwatch` does with `data.INFO`) rather than
  read the logs afterwards.

## Signal source

```
$ cat /proc/net/wireless
Inter-| sta-|   Quality        |   Discarded packets               | Missed | WE
 face | tus | link level noise |  nwid  crypt   frag  retry   misc | beacon | 22
 wlan0: 0000   90.  -37.  -256.       0      0      0      0      0        0
 wlan1: 0000    0.  -256.  -256.       0      0      0      0      0        0
```

Column 4 (`level`, with a trailing `.`) is the signal in dBm and agrees with
`iw dev wlan0 link` (`signal: -37 dBm`). The driver reports no noise level
(`-256`). `wlan1` is unused. `iw dev wlan0 station dump` prints nothing on
this firmware.

## Position source

Line counts in one 15-minute planner log of a mopping job (20,726 lines),
all lines containing `pose`, numbers masked:

| Count | Line |
|---|---|
| 2474 | `UpdatePose - BodyPose N, N, N` |
| 89 | `LocalPlannerWalker::Walk - dwa v=N, w=N, pose(N, N, N), grid[N N]` |
| 46 | `_updateLocalMap - pose jump or trapped in small area, reset localmap` |
| 44 | `SlamCostmapNDLayer::_updateAIDataInView - type N, pose = [N, N], ...` |
| 22 | `WallFollowMotion::_checkTrappedInSmallArea - new robot pose(N,N,N)` |
| 13 | `LocalPlannerWalker::Stop - slam pose(N, N, N), grid pose[N N]` |

Only `BodyPose` is dense enough. Neighbouring lines show the units (positions
replaced with made-up ones):

```
15:56:53.975 UpdatePose - BodyPose -1217, 2141, -111
15:56:54.022 LocalPlannerWalker::Walk - dwa v=0.24, w=0.27, pose(-1.22, 2.13, -1.96)
15:56:55.016 UpdatePose - BodyPose -1257, 1903, -89
15:56:55.073 LocalPlannerWalker::Walk - dwa v=0.24, w=-0.04, pose(-1.25, 1.89, -1.55)
```

x/y agree to within a centimetre; theta −89° = −1.55 rad. The `pose jump ...
reset localmap` lines may mark relocalisation jumps worth filtering out.

## wifimap

- `robot/wifimap.sh` follows `planner.INFO` with `tail -F` (survives the log
  rotation) and feeds `robot/wifimap.awk`. On each `BodyPose` line, at most
  once per second of log time, it re-reads `/proc/net/wireless` and writes
  `t,x_mm,y_mm,theta_deg,dbm,bssid,freq_mhz` to `/userdata/wifimap/job-<epoch>.csv`.
  BSSID and frequency come from `iw dev wlan0 link` every 10 s. A pause of
  more than 15 minutes starts a new job file; the oldest files beyond 100
  are deleted. Samples with no link keep an empty `dbm`, so dead zones show.
- Times come from the glog timestamps (no `systime()`), so the awk also runs
  with macOS awk and can be replayed on saved planner logs.
- `tools/wifimap.py` converts with the fit above, drops samples that jump
  more than 1.5 m within 2 s (relocalisation), and averages dBm per 25 cm
  cell over all jobs.

### Verification

- Replaying the first 3,000 lines of a job's planner log through the awk on
  the robot (busybox awk, real `/proc/net/wireless` and `iw`) took 0.4 s and
  wrote 94 samples (one per second of movement, about 52 bytes each) with
  dBm, BSSID and frequency filled in.
- The full daemon, run in `/tmp` against a fake `planner.INFO` that was
  rotated midway, recorded lines from both files and stopped cleanly on
  `TERM` (job file closed, pid file and fifo removed, no leftover `tail`).
- All 94 samples, converted with the +40/+5 cm fit, land on floor pixels
  of the Valetudo map; without the offset only 52 do.

## Open questions

- Whether `/proc/net/wireless` updates often enough to show a change between
  samples a second apart, or whether the driver averages it.
- Whether the coordinate fit holds across map resets (new map, or a moved
  dock).
- A Valetudo map layer (patch) instead of the separate HTML page.
