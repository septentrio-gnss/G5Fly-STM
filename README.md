<a name="readme-top"></a>
<div align="center">

<img src="resources/marketing/flyer-marketing-stm.jpg" alt="G5Fly STM: plug-and-play Septentrio GNSS for drones, with a Septentrio mosaic-G5 and an STM32G473 running ArduPilot AP_Periph, for any 30.5 x 30.5 mm flight controller" width="100%">

**Open-source Septentrio GNSS board for FPV drones.**

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-blue.svg)](https://www.oshwa.org/definition/)
![Form factor](https://img.shields.io/badge/Form%20factor-30.5%20x%2030.5%20mm-orange.svg)
![ArduPilot](https://img.shields.io/badge/ArduPilot-AP__Periph-green.svg)
![DroneCAN](https://img.shields.io/badge/Interface-DroneCAN-purple.svg)
![KiCad](https://img.shields.io/badge/Made%20with-KiCad-314CB0.svg)

</div>

G5Fly STM puts a Septentrio Mosaic-G5 GNSS receiver on a 30.5 x 30.5 mm FPV stack board. It mounts directly in your drone's stack and connects to your ArduPilot flight controller over DroneCAN or UART. An STM32G473 runs the AP_Periph firmware on board.

This repository contains the hardware design (KiCad), the production files and the AP_Periph firmware configuration.

G5Fly STM is part of the [G5Fly](https://github.com/septentrio-gnss/G5Fly) family of open-source Septentrio GNSS boards.

<table>
  <tr>
    <td><strong>Author</strong></td>
    <td><a href="https://github.com/TheophileRaimbault">Théophile Raimbault</a></td>
  </tr>
  <tr>
    <td><strong>Contributors</strong></td>
    <td><a href="https://github.com/amelaille">Amélie Hidalgo Peryllous</a>, <a href="https://github.com/robbe2000martens">Robbe Martens</a></td>
  </tr>
  <tr>
    <td><strong>Maintainer</strong></td>
    <td>Septentrio GNSS GitHub user (<a href="mailto:githubuser@septentrio.com">githubuser@septentrio.com</a>)</td>
  </tr>
  <tr>
    <td><strong>License</strong></td>
    <td><a href="https://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0</a> and <a href="https://www.oshwa.org/definition/">Open Source Hardware</a></td>
  </tr>
</table>

<details open>
<summary><strong>Table of contents</strong></summary>

- [Why G5Fly STM on your drone?](#why-g5fly-stm-on-your-drone)
- [About the project](#about-the-project)
  - [What is G5Fly?](#what-is-g5fly)
  - [What is a mosaic-G5 module?](#what-is-a-mosaic-g5-module)
  - [Who is Septentrio?](#who-is-septentrio)
  - [Who is STMicroelectronics?](#who-is-stmicroelectronics)
- [Who is this repository for?](#who-is-this-repository-for)
- **[User guide](#user-guide)**
  - [Getting started on an FPV drone](#getting-started-on-an-fpv-drone)
  - [Interfaces](#interfaces)
  - [Antenna](#antenna)
  - [Also compatible with the NXP MR-MCXN-T1 hub](#also-compatible-with-the-nxp-mr-mcxn-t1-hub)
- **[Developer guide](#developer-guide)**
  - [Deliverables](#deliverables)
  - [Production and manufacturing](#production-and-manufacturing)
  - [Hardware design](#hardware-design)
  - [Firmware development](#firmware-development)
  - [Repository structure](#repository-structure)
  - [Contributing](#contributing)
- [License](#license)

</details>

## Why G5Fly STM on your drone?

- **Fits your FPV stack**: 30.5 x 30.5 mm mounting pattern, stacks directly with standard flight controllers and ESCs
- **Septentrio Mosaic-G5 accuracy**: multi-constellation, multi-frequency GNSS
- **Plug-and-play with ArduPilot**: AP_Periph node with DroneCAN support
- **Drone-standard connectors**: JST-GH connectors for DroneCAN, UART and I2C
- **Flexible antenna power**: 3.3 V or 5 V active antenna supply, selected with a jumper
- **Fully open source**: schematics, PCB, BOM and firmware configuration

<table>
  <tr>
    <td align="center"><img src="resources/board/G5Fly-STM_fpv_top.png" alt="G5Fly STM top view" width="300"><br><strong>Top</strong></td>
    <td align="center"><img src="resources/board/G5Fly-STM_fpv_bottom.png" alt="G5Fly STM bottom view" width="300"><br><strong>Bottom</strong></td>
  </tr>
</table>

## About the project

### What is G5Fly?

G5Fly is a family of open-source GNSS boards that brings Septentrio's high-precision positioning to drones and mobile robots. Each board combines a Septentrio mosaic-G5 receiver with a microcontroller on a compact board that fits a standard 30.5 x 30.5 mm FPV stack and stacks on the NXP MR-MCXN-T1 hub. G5Fly comes in two variants: [G5Fly STM](https://github.com/septentrio-gnss/G5Fly-STM) and [G5Fly NXP](https://github.com/septentrio-gnss/G5Fly-NXP). This repository is the STM variant.

### What is a mosaic-G5 module?

The [mosaic-G5](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules) is a compact GNSS receiver module from Septentrio, engineered for high reliability and precise positioning. It tracks all major GNSS constellations (GPS, Galileo, GLONASS, BeiDou) on multiple frequency bands, providing accurate positions while keeping power consumption low.

Several versions of the mosaic-G5 exist for different applications. The G5Fly prototypes are built with a mosaic-G5 P6.

| Features | [mosaic-G5 P1](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-g5-p1) | [mosaic-G5 P3](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-G5-P3) | [mosaic-G5 P3H](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-G5-P3H) | [mosaic-G5 P6](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-G5-P6) | [mosaic-G5 P8](https://www.septentrio.com/en/products/gnss-receivers/gnss-receiver-modules/mosaic-g5-p8) |
|---|---|---|---|---|---|
| Functionality | High-precision positioning | High-precision positioning | High-precision positioning + heading | High-precision positioning + heading | High-precision positioning + heading with top resilience |
| Use cases | Robotics (e.g. robotic mowers), GIS devices | UAV, commercial mowers, industrial robotics, survey, marine navigation | Marine navigation, machine control, autonomous vehicles, survey | Autonomous vehicles, marine navigation, machine control, survey | Defense, high-end autonomous systems, robotics, marine navigation, survey, machine control |
| GNSS bands | Triple-band | Quad-band | Quad-band | Quad-band | Quad-band |
| RTK support | Yes | Yes | Yes | Yes | Yes |
| Dual antenna | No | No | Yes | Yes | Yes |
| Heading | No | No | Yes | Yes | Yes |
| Anti-jamming and anti-spoofing (AIM+) | Basic | Advanced | Advanced | Premium | Ultra (top resilience) |

### Who is Septentrio?

[Septentrio](https://web.septentrio.com/GH-SSN-home) designs, manufactures and sells high-precision, multi-frequency GNSS receivers for demanding applications. Its receivers are used in many industries: UAVs, robotics, automotive, marine, construction, machine control, precision agriculture, surveying, mapping and scientific research. They deliver positioning down to centimeter level and are designed to keep performing in challenging environments.

Septentrio's technology combines advanced GNSS signal processing with [AIM+ (Advanced Interference Monitoring and Mitigation)](https://www.septentrio.com/en/learn-more/advanced-positioning-technology/aim-anti-jamming-protection), which protects your application against jamming (RF interference) and spoofing (malicious attacks).

### Who is STMicroelectronics?

[STMicroelectronics](https://www.st.com/) is a global semiconductor company. Its STM32 microcontrollers are among the most widely used in drone flight controllers and peripherals, and they are natively supported by ArduPilot. G5Fly STM uses an STM32G473 to run ArduPilot AP_Periph.

## Who is this repository for?

This documentation has two parts. Pick the one that matches what you want to do.

| | [User guide](#user-guide) | [Developer guide](#developer-guide) |
|---|---|---|
| **For** | Drone builders who want to install and fly the board as-is | Hardware and firmware developers who want to manufacture, modify or extend the board |
| **You will find** | Setup on an FPV drone, interfaces, antenna, MR-MCXN-T1 compatibility | Production files, hardware design, AP_Periph configuration, repository structure, contribution rules |

# User guide

This part explains how to install, connect and use G5Fly STM. You do not need to modify the hardware or the firmware.

## Getting started on an FPV drone

> 📖 **Full guide: [firmware/README.md](firmware/README.md)**: firmware build and flashing, mosaic-G5 configuration and ArduPilot parameters.

1. **Get a board**: have it manufactured from the production files (see [Production and manufacturing](#production-and-manufacturing)).
2. **Set the antenna voltage**: solder `JP1` according to your antenna (see [Antenna](#antenna)).
3. **Flash the firmware**: build and flash AP_Periph using the configuration in [firmware](firmware/).
4. **Mount it in the stack**: install the board on the 30.5 x 30.5 mm pattern.
5. **Wire it to the flight controller**: use DroneCAN (recommended) or UART, then power it from the 5 V supply of the stack or via USB on the bench.
6. **Configure ArduPilot**: enable the DroneCAN GPS in Mission Planner (see [firmware/README.md](firmware/README.md)). With a PX4 flight controller, set `UAVCAN_ENABLE = 2`, `UAVCAN_SUB_GPS = 1` and `UAVCAN_SUB_MAG = 1` in QGroundControl, then reboot.
7. **Check before flying**: verify the status LEDs and wait for a valid GNSS fix outdoors.

## Interfaces

<p align="center">
  <img src="resources/marketing/flyer_g5fly-stm.jpg" alt="G5Fly STM interfaces: top and bottom views with numbered connectors and the interface table" width="100%">
</p>

- **DroneCAN**: recommended link to the flight controller
- **UART**: direct serial link to the flight controller or a companion computer
- **I2C**: for external sensors
- **USB**: power and configuration on the bench
- **Reset input and status LEDs**

## Antenna

- Use an active antenna only with the voltage specified by the antenna manufacturer.
- Check the antenna connector and the `JP1` configuration before powering the board.
- On the drone, route the antenna cable away from the VTX, ESCs and motor wires, and mount the antenna with a clear view of the sky.

> [!WARNING]
> **Solder `JP1` before using an active antenna.** If the jumper is left open, the `VANT` net is not powered and the antenna may not work, causing a significant loss of GNSS performance. Select only one voltage according to the antenna datasheet.

<table>
  <tr>
    <td align="center"><img src="resources/board/Vant-3V3.png" alt="JP1 configured for 3.3 V antenna power" width="300"><br><strong>3.3 V antenna</strong><br>Connect <code>VANT</code> to <code>+3.3V_RF</code>.</td>
    <td align="center"><img src="resources/board/Vant-5V.png" alt="JP1 configured for 5 V antenna power" width="300"><br><strong>5 V antenna</strong><br>Connect <code>VANT</code> to <code>+5V</code>.</td>
  </tr>
</table>

### Recommended antennas

- D-Helix HX-CHX600A
- D-Helix HX-CH7609A
- Calian HC990EXF

An SMA-to-MMCX adapter is often needed to connect these antennas to the board.

## Also compatible with the NXP MR-MCXN-T1 hub

G5Fly STM is designed for FPV drones first, but it also works with the NXP MR-MCXN-T1 hub through its DF40 connector.

<table>
  <tr>
    <td align="center"><img src="resources/mr-mcxn-t1/3D_Housing_G5Fly_t1.png" alt="G5Fly in the MR-MCXN-T1 housing" width="300"><br><strong>MR-MCXN-T1 housing</strong></td>
    <td align="center"><img src="resources/mr-mcxn-t1/Connector-DF40.png" alt="DF40 connector" width="300"><br><strong>DF40 connector</strong></td>
  </tr>
</table>

The DF40 connector carries the GNSS UART, the PPS and Event A signals, and the 5 V supply from the hub.

To get started on the hub, see the [G5Fly NXP repository](https://github.com/septentrio-gnss/G5Fly-NXP). It provides a Zephyr test application for the MR-MCXN-T1 that reads the GNSS position over NMEA, measures the PPS, and sends Event A pulses.

For an overview of the hardware and software integration, see the [MR-MCXN-T1 integration slides](resources/mr-mcxn-t1/NXP%20integration%20HW-FW.pdf).

# Developer guide

This part is for developers who want to manufacture the board, understand its design, change the firmware or contribute to the project.

## Deliverables

This repository provides everything needed to build, use and modify G5Fly STM.

| Category | Files | Description |
|---|---|---|
| Hardware design | [G5FLY.kicad_pro](hardware/versions/v1/kicad/G5FLY.kicad_pro) | KiCad project |
| | [G5FLY.kicad_sch](hardware/versions/v1/kicad/G5FLY.kicad_sch) | KiCad schematic |
| | [G5FLY.kicad_pcb](hardware/versions/v1/kicad/G5FLY.kicad_pcb) | KiCad layout (6 layers) |
| | [G5FLY_STM_schematics.pdf](resources/schematics/G5FLY_STM_schematics.pdf) | Schematic in PDF |
| | [hardware/common/libraries](hardware/common/libraries) | KiCad symbols and footprints |
| | [hardware/common/3d_models](hardware/common/3d_models) | 3D models of the components, including the [mosaic-G5](hardware/common/3d_models/mosaic-G5.STEP) |
| | [design-rules.md](hardware/common/design_rules/design-rules.md) | Track, via and clearance rules |
| Production | [G5Fly_STM_v1.zip](hardware/versions/v1/kicad/production/G5Fly_STM_v1.zip) | Gerber files |
| | [G5Fly_STM_v1_bom.csv](hardware/versions/v1/kicad/production/G5Fly_STM_v1_bom.csv) | Bill of materials, with LCSC part numbers |
| | [G5Fly_STM_v1_positions.csv](hardware/versions/v1/kicad/production/G5Fly_STM_v1_positions.csv) | Component placement file (CPL) |
| Firmware | [hwdef.dat](firmware/SeptentrioG5Fly/hwdef.dat), [defaults.parm](firmware/SeptentrioG5Fly/defaults.parm) | ArduPilot AP_Periph board definition and default parameters |
| Documentation | [DESIGN.md](DESIGN.md) | Hardware design guide |
| | [PRODUCTION.md](PRODUCTION.md) | Production and ordering guide |
| | [firmware/README.md](firmware/README.md) | Firmware build, flashing and configuration |
| | [VERSIONING.md](VERSIONING.md), [GUIDELINES.md](GUIDELINES.md) | Board versions and contribution rules |
| | [NXP integration HW-FW.pdf](resources/mr-mcxn-t1/NXP%20integration%20HW-FW.pdf) | MR-MCXN-T1 integration slides |

## Production and manufacturing

> 📖 **Full guide: [PRODUCTION.md](PRODUCTION.md)**: PCB order parameters, part sourcing, consigned mosaic-G5 modules, placement checks and regeneration of the production files.

The production files in [hardware/versions/v1/kicad/production](hardware/versions/v1/kicad/production/) are ready for JLCPCB: Gerbers ([G5Fly_STM_v1.zip](hardware/versions/v1/kicad/production/G5Fly_STM_v1.zip)), BOM with LCSC part numbers, and placement file (CPL). They are generated from the KiCad project and match the validated v1 board.

### JLCPCB requirements

- 6-layer FR-4 PCB, 1.6 mm, OSP finish, epoxy filled & capped vias (all parameters in [PRODUCTION.md](PRODUCTION.md#4-ordering-the-pcb)).
- Add this remark to the order: `PCB Requirement: User.1 layer should be used as the V-cut guide layer.`
- The mosaic-G5 (`U1`) is not sold by JLCPCB: it must be sent to JLCPCB as a consigned part before assembly.
- After an assembly order, check the placement corrected by JLCPCB in the order history.

## Hardware design

> 📖 **Full guide: [DESIGN.md](DESIGN.md)**: overall architecture, component selection and board organization, custom derivative boards, manufacturing and validation recommendations.

Useful resources:

- STM32 schematic: [resources/schematics/G5FLY_STM_schematics.pdf](resources/schematics/G5FLY_STM_schematics.pdf)
- Block diagram: [resources/schematics/G5Fly_STM32_drawio.png](resources/schematics/G5Fly_STM32_drawio.png)

## Firmware development

> 📖 **Full guide: [firmware/README.md](firmware/README.md)**: pin mapping, build, flashing, mosaic-G5 configuration and AP_Periph parameters.

The STM32G473 runs ArduPilot AP_Periph. The board configuration (`hwdef.dat`, `defaults.parm`) is in [firmware/SeptentrioG5Fly](firmware/SeptentrioG5Fly).

## Repository structure

- [hardware](hardware): KiCad projects, libraries, 3D models, design rules and production files
- [firmware](firmware): AP_Periph configuration (`hwdef.dat`, `defaults.parm`)
- [resources](resources): photos, marketing visuals, schematics and MR-MCXN-T1 integration documents

## Contributing

> 📖 **Read first: [GUIDELINES.md](GUIDELINES.md)** (contribution rules) and **[VERSIONING.md](VERSIONING.md)** (board versions and changes between them).

# License

The G5Fly hardware design files (schematics, PCB layouts, production files) and documentation are released under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). See the [LICENSE](LICENSE) file for the full text.

You are free to share and adapt this design, including for commercial purposes, as long as you:
- **give appropriate credit** to Septentrio and the original authors,
- **indicate if changes were made**,
- **distribute your derivatives under the same license**.

G5Fly is open-source hardware and follows the [Open Source Hardware Definition](https://www.oshwa.org/definition/).

<p align="right"><a href="#readme-top">Back to top ↑</a></p>