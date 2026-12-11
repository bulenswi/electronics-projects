# PCB-ESP32-001 — ESP32 Prototyping Board

**Revision:** V001 | **Status:** Design-stage prototype | **Designed:** December 2026

![Top view of the ESP32 Prototyping Board](images/pcb-v001-top.png)

*KiCad render of the actual V001 PCB layout, shown without assembled components. Not a photograph or evidence of a manufactured or tested board.*

## The idea

While experimenting with ESP32 microcontrollers, sensors and other modules, I wanted a practical bench platform that would reduce repetitive breadboard wiring. This custom PCB brings power distribution, I²C connectivity, independent switches and measurement points together on a single board.

The ESP32 itself is connected externally. The design uses two replaceable LM2596 adjustable DC-DC modules to provide nominal 3.3 V and 5 V rails from a 12 V DC supply. It is intended for low-voltage experimentation, not mains switching.

## Design overview

| Feature | V001 design |
| --- | --- |
| Input supply | 12 V DC (nominal) |
| Power distribution | 4 × 12 V, 6 × 3.3 V, 4 × 5 V outputs |
| External controller | Dedicated jumper-enabled 5 V supply; external I²C master connector |
| DC-DC modules | 2 × LM2596 (plug-in) |
| I²C distribution | 8 device connectors; selectable pull-up resistors |
| Test inputs | 3 independent slide switches and 4 push-buttons, with separate terminals |
| Measurement | 10 test points and 4 power indicator LEDs |
| Protection concept | Input fuse and P-channel MOSFET reverse-polarity protection |
| PCB size | 180 × 75.5 mm |
| PCB thickness | 1.6 mm |
| Copper layers | 2 |
| Mounting | 6 × 3.2 mm holes |
| CAD tool | KiCad 10 |

All specifications describe the design, not measured production performance. The maximum load currents and protection ratings are not yet validated.

## Development and validation

- Schematic and routed PCB completed for V001.
- KiCad review: no reported ERC/DRC errors, no unconnected items and no schematic-to-PCB parity issues. Library-link warnings remain because the review environment did not have the full library configuration.
- Physical assembly, regulator calibration, supply loading and USB backfeed checks are still pending.
- Manufacturing outputs need to be regenerated from the final saved and reviewed design.

The external controller supply jumper is not automatic USB/external power selection. Hardware must be checked and tested before connecting an ESP32 or other loads.

## Public release

| Item | Availability |
| --- | --- |
| V001 design preview | [Top-side render](images/pcb-v001-top.png) |
| Project description | This page |
| Editable KiCad source | Private |
| Gerber and drill files | Upon request after successful prototype validation; not yet available for V001 |
| Physical test results | Pending |
| License | Pending |

### Manufacturing files

Gerber and drill files for validated PCB revisions are available upon request. For this project, manufacturing files will only be considered for release after successful prototype tests and review of the final production export. Revision V001 is not yet available for manufacture.

If you are interested in reproducing this project or exchanging technical ideas, feel free to contact me through my personal website: [www.wimbulens.be](https://www.wimbulens.be). Please mention project **PCB-ESP32-001** and the desired revision.

Editable KiCad source files are not publicly distributed.

**Prototype only. Not approved for fabrication or operation.**

## About

Designed by Wim Bulens, Belgium. See [www.wimbulens.be](https://www.wimbulens.be) and my [3D Print Projects](https://github.com/bulenswi/3d-print-projects) for related work.

[Back to the project library](../../README.md)
