# Investigation: wide berth around obstacles

**Status:** solved (cause found by static analysis and logs from one clean, two
passes). With the `obstaclegap` patch installed (all nodes came back after the
restart), the first clean confirms the new 270 mm threshold (see "First clean
with `obstaclegap`"). Usage: [obstaclegap guide](https://github.com/lyarenei/j15-stuff/blob/master/docs/obstaclegap.md).

## Symptom

The robot keeps more distance than needed from obstacles and leaves the
floor right around them uncleaned.

## Summary

For objects the camera recognises (shoes, scales, pet bowls, furniture and so
on), `planner_node` brakes and turns away at a fixed distance that depends on
the object type, measured from the robot's centre:

| Level | Distance (centre) | Gap to the bumper (radius ≈ 175 mm) | Types (planner `AiType`) |
|---|---|---|---|
| 0, 1 | none (types never trigger) | | 5, 9–13, 19–22, 27 |
| 2 | **350 mm** | ≈ 17.5 cm | 1–4, 7, 17, 23, 24, 26, 28, 29, 31, 32, 35–38 |
| 3 | **350 mm** | ≈ 17.5 cm | 0, 14–16, 18 |
| 4 | **400 mm** | ≈ 22.5 cm | 6, 8, 25, 30, 33, 34 (and 9 when a config flag at `PlannerConfig+0x443` is set) |

That 17–22 cm gap is the uncleaned ring around obstacles. The values are
hard-coded, not in `planner.json`, so no setting changes them. The
"AI Obstacle Classification" quirk (normal/smart/super) isn't read on this
path at all.

**Planner `AiType` = Valetudo obstacle ID − 1.** Valetudo's IDs come from
`AI_OBSTACLE_IDS` in `MideaConst.js` and the photo names in
`/userdata/aiimgs/<id>-…jpg`. Photo times line up with the first planner
trigger of each object:

| Photo | Planner trigger |
|---|---|
| ID 5 textiles, 13:37:20 | type 4, 13:37:21 |
| ID 4 weighing scale, 13:54:13 | type 3, 13:54:15 |
| ID 7 electric wire, 13:54:57 | type 6, 13:55:06 |

Observed: the robot was circling a weighing scale at the time of the type-3
triggers. Named with that offset:

| Planner type | Object (Valetudo ID) | Level | Turns away at |
|---|---|---|---|
| 0 | shoes (1) | 3 | 350 mm |
| 1 | trash can (2) | 2 | 350 mm |
| 2 | pet bowl (3) | 2 | 350 mm |
| 3 | weighing scale (4) | 2 | 350 mm |
| 4 | textiles (5) | 2 | 350 mm |
| 5 | entrapping furniture (6) | 1 | never (handled elsewhere) |
| 6 | electric wire (7) | 4 | 400 mm |
| 7 | charging base (8) | 2 | 350 mm |
| 8 | feces (9) | 4 | 400 mm |
| 17 | pedestal (18) | 2 | 350 mm |
| 23 | power strip (24) | 2 | 350 mm |

Entrapping furniture (planner 5) has photos but never shows up as a trigger,
which fits its level 1. Which object `PlannerConfig+0x443` raises (planner 9,
Valetudo ID 10) isn't known.

## Evidence

### Logs (one clean, about 60 k planner lines)

`_updateAIVirtualBumper - ai trigger, type = T , dis = D` is logged only when
`D` < the type's threshold (see the code below). Observed:

| Type | Lines | `dis` range (mm) | Threshold |
|---|---|---|---|
| 3 | 1269 | 272–349 | 350 |
| 4 | 163 | 284–349 | 350 |
| 1 | 39 | 326–349 | 350 |
| 6 | 100 | 357–378 | 400 |

Every maximum sits just below its threshold, so the threshold is what
triggers the turn.

Other avoidance sources in the same log are tighter. Source 1 (probably lidar)
`virtual bumper dis` is 189–262 mm, and `planner.json`
`virtual_bumper_max_distance` is 227 mm.

### Code (`planner_node`, sha256 `8a378562…c47669`)

- `AIMapHelper::Init` (`0x64e0b0`) fills three hash maps:
  - `AiType → VirtualBumperLevel` from the 39 `{type, level}` pairs at
    `0x7e5408`;
  - `VirtualBumperLevel → distance (mm)` from the 5 pairs at **`0x7e5540`**:
    `{0,0} {1,0} {2,350} {3,350} {4,400}`. The 24 bytes from `0x7e5550`
    (`02 00 00 00 5e 01 00 00 03 00 00 00 5e 01 00 00 04 00 00 00 90 01 00 00`)
    occur only once in the file;
  - `AiType → minimum confidence` from `0x7e5568`: 0.6 for every type.

  If `PlannerConfig+0x443` is set, type 9 (feces) is raised to level 4.
- `AIMapHelper::GetFrontVirtualBumperInfo` (`0x64f3c0`) runs only when
  `PlannerConfig+0x440` is set and the mode at `+0x400` is 3. It walks the AI
  rects, computes the distance and bearing from the robot centre, and keeps the
  nearest rect that is within −90°…+60°, has confidence > 0.6 and level > 1,
  and is still unconfirmed (`+0x90` < 0.05). It returns the type, the distance
  and the level's threshold from the table above.
- `VirtualBumperUpdate::_updateAIVirtualBumper` (`0x66a8f0`) stores that and
  logs the trigger when distance < threshold.

[Corner cleaning investigation](corner-cleaning-investigation) maps `+0x440` to
`wf_ai_circular_enable`, which is `false` in `planner.json`. The triggers in
the logs show that the path does run, so either something sets the flag at
runtime or that mapping is off. Not resolved.

### Not the cause

- `c_b` / `r_b` in `_semanticMapCallBack` lines are confidence values from the
  semantic SLAM node, passed through as floats. They aren't buffers.
- Valetudo settings at the time: obstacle avoidance on, AI classification
  "smart", pet avoidance off, Big Object Recognition on, Edge Deep Vacuum on,
  route "deep".

## Second pass (criss-cross) gets closer

Observed during the same zone clean: the second pass
went much closer to obstacles. The planner logs split each area into four
phases. Area 1 starts at 13:36:53, area 2 at 13:53:00, and the horizontal pass
starts at 13:44:16 and 14:04:47 (`CalCovLineDir - change kVertical to
kHorizontal`). Every phase has the same avoidance switches (`ai_obs=1`,
`avoid_ai_obs:1`). The difference is the distance at which an object is first
reported:

| Phase | Closest AI trigger (mm, centre) |
|---|---|
| area 1, vertical, edge walk | 308 |
| area 1, horizontal, edge walk | 284 |
| area 2, vertical, edge walk | 273 |
| area 2, vertical, zigzag | 239 |
| area 2, horizontal, edge walk | **211** |

The 211 mm approach (14:08:08) came out of this sequence:

1. The robot was in `CrossObsByLineLaser`, edging around an obstacle by line
   laser. On this path the AI threshold doesn't stop it, and the first AI
   trigger arrived at 280 mm.
2. `WFFindwall` switched to **`CrossObsByAI`** ("last bumper is ai
   virtualbumper, transit to wallfollow ai circular"). It drives a circle of
   **`predictradius = 0.40` m** around an estimated object centre
   (`_getAiCircularTraj`, followed by LQR).
3. Along that circle the robot passed 255 mm and then 221 mm, at −45°, beside
   the object.

So there are two mechanisms. In a zigzag line the robot turns away at the
350/400 mm threshold, which is wide. During the edge walk it circles the
object at 0.40 m from an estimated centre, and when that estimate is off, the
path runs close. The edge walk doesn't apply the threshold while it crosses by
line laser. This explains closer approaches during an edge walk. Observed: the close
approach was the robot circling a weighing scale.

The same type-3 object (the weighing scale), at one fixed map position,
was approached over and over: 1269 triggers in the first log, ≈ 2500 in the
second. No `3-*.jpg` photo exists because the photos use Valetudo's IDs
(`4-*.jpg` here; see the mapping in the summary).

Geometry: a scale is roughly a 30 cm square. On a 0.40 m circle around its
centre, the robot's centre passes about 19–25 cm from the scale's corners and
sides. That leaves roughly 1.5–7.5 cm to the bumper, which matches the
211–255 mm `dis` values. Circling is the mode that gets close. The
straight-line turn-away at 350 mm is the one that leaves the gap.

## Fix: `obstaclegap`

[`robot/obstaclegap.sh`](https://github.com/lyarenei/j15-stuff/blob/master/robot/obstaclegap.sh), installed with `./install.sh obstaclegap-install`.
It patches the level → distance table in a copy of `planner_node` and
bind-mounts the copy over `/usr/navi/planner_node`, the same way `roomorder`
handles `manager_node`.

- Levels 2 and 3 go from 350 → **270 mm**. That's 12 bytes at file offset
  `0x3e5554` (VA `0x7e5554`): `5e010000 03000000 5e010000` →
  `0e010000 03000000 0e010000`. Only two bytes actually change.
- Level 4 stays at 400 mm (electric wire, feces, and the others listed in
  the summary).
- Stock sha256 `8a378562…c47669`, patched
  `b2796930c78ecca413b9fba793a0f1c6cb900d0b77283c5588e7a46d1ead6a38`
  (checked locally against the dump).
- `AIMapHelper::Init` copies the table with `add x3, x22, #0x138` /
  `ldp ... [x3]` / `ldp ... [x3, #0x10]` / `ldr ... [x22, #0x158]`
  (`0x64e1d8`). Nothing else in the binary reads it as an immediate.
- **Not changed:** the other `350` immediates in the binary.
  `LocalMapHelper::CalVirtualBumperObstacles*` passes 350 as the search radius
  to `LocalMap::GetSlowDownInfo` for every obstacle type. The rest are config
  defaults (`PlannerConfig`, `WallFollowConfig`, `SpeedCommand`,
  `MotionConfig`).
- If `roomorder` is installed as well, each one restarts the nodes once at
  boot.

Trade-off: these objects get avoided because the robot shouldn't touch them
(wires, feces, scales it could climb). A lower threshold gives it less room to
stop and turn. The first test should lower only levels 2 and 3, leave level 4,
and watch wires and shoes.

## First clean with `obstaclegap`

Mop job, area coverage, 15:29–16:22: about 44 min of cleaning plus two
trips back to the dock of about 4 min each. Five planner logs (≈ 84 k lines).
Patch installed while docked, before the job.

| Type | Object | Level | Lines | `dis` range (mm) | Threshold |
|---|---|---|---|---|---|
| 1 | trash can | 2 | 354 | 215–**269** | 270 (was 350) |
| 6 | electric wire | 4 | 729 | 209–**399** | 400 (unchanged) |

- The type-1 maximum is now 269, just under the patched 270 (before the patch:
  326–349). The planner reads the patched table, so the turn-away happens
  8 cm later.
- 285 of the 354 type-1 triggers fall in the two `CrossObsByAI` circling
  episodes (15:32, 16:16; `predictradius = 0.4`), counting the rotation that
  leads into each. That's where most values below 250 come from (182 lines),
  as on the second pass of the earlier clean.
- The other 69 came during point-to-point navigation (`P2PNaviMotion`): 45
  within one second at 15:49 (229–231 mm), the rest at 16:14 and 16:16
  (262–269 mm).
- The 113 wire triggers below 300 mm all come from one moment
  (16:17:50–16:17:52, 209–223 mm). The robot was on a zigzag line. The lidar
  virtual bumper (source 1, ≈ 219–234 mm) had stopped it, and it was turning
  in place at one spot. The very first wire trigger of that
  episode was already at 223 mm. So the wire rect appeared (or entered the
  −90°…+60° window) only after the robot was inside 400 mm. The cause is late
  detection, not the patch, since level 4 isn't changed.
- That wire rect (`SlamCostmap2DLayer::_mergeAIRect`) was first merged at 16:17:50, the same second as the first
  trigger. The camera saw the wire only from about 21–25 cm. Location: a
  bare wall corner.
- **False positive.** There's no cable or any other object
  at that corner. The detector scored it 0.85–0.87 on the first frames, and
  the merged score fell to 0.68. That's above the 0.6 minimum, but it would
  have passed a higher minimum too. The lidar had already stopped the robot
  at the wall, so the false wire only changed the turn. Raising the
  confidence table (`0x7e5568`) wouldn't reliably filter this one out, so
  it's left alone.
- No weighing scale (type 3) this time.

### Planner coordinates on the Valetudo map

Planner poses (`SetPosVirtualKnock`, `_mergeAIRect`, `slam pose`) are in
metres, with the SLAM origin at the dock. Valetudo map coordinates are in cm.
Fitted against the job's Valetudo path (404 of 442 knock poses land on path
pixels):

```
valetudo_x = charger_x + 40 + 100 * x
valetudo_y = charger_y +  5 - 100 * y      (charger_x, charger_y: dock position on the map)
```

The +40/+5 cm offset is probably the gap between the planner origin and
the charger entity. Planner `grid = [400 + x/0.05, 400 − y/0.05]` (801×801,
5 cm).

## Open questions

- Large objects of types 1000–1007 (Valetudo shows "Unknown ID 100x", from
  Big Object Recognition) go to `SemanticCostmap2DLayer`, not to this
  virtual bumper. Does that layer keep the coverage path away from them too?
  Cheap test: one clean with Big Object Recognition off, then compare.
- What sets `PlannerConfig+0x440` at runtime?
- Which object is planner type 9 (Valetudo ID 10), which `PlannerConfig+0x443` raises to level 4?

## Method

Logs: `/userdata/logs/app/planner/planner.*.log*` copied off the robot during
a clean, read-only. Code: Ghidra via REA on `dumps/x2/usr/navi/planner_node`
(same sha256 as the robot's), plus a Python read of the `.rodata` tables.
