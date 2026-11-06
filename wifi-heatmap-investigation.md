# Investigation: Wi-Fi coverage heatmap

**Status:** open. Data sources found on the robot; nothing built yet.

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

Only `BodyPose` is dense enough. Neighbouring lines show the units:

```
15:56:53.975 UpdatePose - BodyPose -1217, 2141, -111
15:56:54.022 LocalPlannerWalker::Walk - dwa v=0.24, w=0.27, pose(-1.22, 2.13, -1.96)
15:56:55.016 UpdatePose - BodyPose -1257, 1903, -89
15:56:55.073 LocalPlannerWalker::Walk - dwa v=0.24, w=-0.04, pose(-1.25, 1.89, -1.55)
```

x/y agree to within a centimetre; theta −89° = −1.55 rad. The `pose jump ...
reset localmap` lines may mark relocalisation jumps worth filtering out.

## Open questions

- Whether `/proc/net/wireless` updates often enough to show a change between
  samples a second apart, or whether the driver averages it.
- Whether the coordinate fit holds across map resets (new map, or after
  relocalisation).
- How to render it: a tool on the computer, or a Valetudo map layer (patch).
