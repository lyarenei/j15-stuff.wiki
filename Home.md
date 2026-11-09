# J15 research wiki

Reverse-engineering notes for the Midea J15 Pro Ultra robot vacuum (RK3566,
Linux, running [Valetudo](https://valetudo.cloud)): hardware, firmware
internals, investigations of specific behaviours, and a protocol comparison
between Valetudo's Midea driver and the firmware. Tools and user guides are in
the [repository](https://github.com/lyarenei/j15-stuff). Addresses and
offsets refer to the exact binaries listed in
[research-workflow](research-workflow#binaries-examined).

## Hardware and firmware

- [hardware](hardware): SoC, storage, camera, sensors, tools present on the robot.
- [firmware-internals](firmware-internals): node layout, IPC (`mass`), logs, boot sequence.
- [modifying-firmware](modifying-firmware): ways to run modified code (bind mounts, boot hook, vendor debug mode).

## Investigations

- [firmware-flashing-investigation](firmware-flashing-investigation): reflashing and brick risk, MaskROM/USB recovery, flash dumps. **Open** (analysis only).
- [mop-lift-investigation](mop-lift-investigation): right mop pad sometimes stays down. **Open**, needs a captured occurrence.
- [room-order-investigation](room-order-investigation): rooms not cleaned in the selected order. **Solved** (Valetudo `cleanSeq` write verified; firmware patch untested).
- [obstacle-avoidance-investigation](obstacle-avoidance-investigation): wide berth around obstacles. **Solved** (threshold table patched).
- [corner-cleaning-investigation](corner-cleaning-investigation): cleaning closer into corners. **Open**, mapped but untested.
- [water-tank-investigation](water-tank-investigation): dock tank level estimation (`tankwatch`). **Open**, constants from one measured job.
- [persistent-logs](persistent-logs): keeping logs across reboots (`persistlog`). **Solved**.
- [feature-leads](feature-leads): firmware features Valetudo doesn't expose (go to point, patrol photos, speaker, battery health, developer tools in the image, config tunables). **Open**, static analysis only.
- [task-types-investigation](task-types-investigation): cleaning states Valetudo never starts (point clean, call clean with person search, carpet and stain passes, target reminder, missed-area report). **Open**; call-clean trigger path and detection chain now mapped.
- [model-capabilities-investigation](model-capabilities-investigation): how one firmware tells robot models and docks apart, the capability flags per robot type and dock series. **Open**, static analysis only.
- [ui-leds-investigation](ui-leds-investigation): who drives the robot and dock LEDs, and how to switch them off. **Open**, config switch tested (dims, doesn't switch off).
- [ir-remote-investigation](ir-remote-investigation): the IR receivers as Linux devices, the firmware's showroom-only remote handling. **Open**, static analysis only.
- [standby-and-charging-investigation](standby-and-charging-investigation): the standby (ERP) mode, wake sources, charge protection. **Open**, static analysis only.
- [wifi-heatmap-investigation](wifi-heatmap-investigation): Wi-Fi signal strength over the map. **Open**, `wifimap` built, not yet run on a real job.

## Valetudo

- [valetudo-comparison](valetudo-comparison): overview of mismatches between Valetudo's Midea driver and the firmware.
  - [valetudo-comparison-toggles-0x9c](valetudo-comparison-toggles-0x9c): every `0x9C` toggle.
  - [valetudo-comparison-status-packet](valetudo-comparison-status-packet): GET_STATUS reply and STATUS event.
  - [valetudo-comparison-settings-commands](valetudo-comparison-settings-commands): all other SETTING commands.
  - [valetudo-comparison-queries-events-errors](valetudo-comparison-queries-events-errors): queries, events, robot and dock error codes.
  - [valetudo-comparison-features](valetudo-comparison-features): features and model fit.
  - [valetudo-comparison-room-info](valetudo-comparison-room-info): per-room info and ordered segment clean.
- [valetudo-patches-design](valetudo-patches-design): why a rebuilt patch series, and what each patch does.

## Methods

- [research-workflow](research-workflow): getting data off the robot, tools, techniques, sanitizing dumps, binaries examined (sha256).

User documentation (installing and using the tools, camera troubleshooting) is in the repository:
[docs/](https://github.com/lyarenei/j15-stuff/tree/master/docs).
