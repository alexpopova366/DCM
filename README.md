<h1 align="center">DCM · Sensor Board</h1>

<p align="center">
  <b>Altium Designer project of the drone sensor board: STM32H743, BNO055, CAN, and antenna</b>
</p>

<p align="center">
  <img alt="Altium Designer" src="https://img.shields.io/badge/Altium%20Designer-PCB-A5915F?logo=altiumdesigner&logoColor=white">
  <img alt="STM32H7" src="https://img.shields.io/badge/MCU-STM32H743-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="Bus" src="https://img.shields.io/badge/Bus-CAN-555555">
  <img alt="Source" src="https://img.shields.io/badge/Source-Altium%20365-A5915F">
</p>

## Overview

The project `PCB_SensorBoard` as downloaded from Altium 365 on 15 November 2026; the repository is named
DCM. An earlier state of the same board, made for the Hopper project of the Space Team Aachen, is in
[`board_for_hopper`](https://github.com/alexpopova366/board_for_hopper).

## Hardware

| Block | Part / sheet |
|---|---|
| Microcontroller | STM32H743VIT6 (`STM32H743VIT6.IntLib`) |
| Motion sensor | BNO055 (`BNO055PCB.PcbLib`) |
| Communication | CAN transceiver TCAN3414 (`CAN_Transceiver.SchDoc`), antenna (`Antenna.SchDoc`) |
| Connector | Würth WR-USB (`Altium_WR-USB (rev24d).IntLib`) |

## Repository layout

```
DCM/
├── PCB_SensorBoard.PrjPcb                  project (open this in Altium Designer)
├── TopSheet.SchDoc                         top-level schematic
├── Antenna.SchDoc, CAN_Transceiver.SchDoc
├── PCB_SensorBoard.PcbDoc                  PCB layout
├── PCB_SensorBoard.BomDoc                  bill of materials
├── *.PcbLib, *.SchLib, *.IntLib            component libraries
├── Constraints.xml, CAMtastic1.Cam
├── Project Outputs for PCB_SensorBoard.zip manufacturing files
└── original_repository*.zip                earlier exports of the project
```

## Getting started

```bash
git clone git@github.com:alexpopova366/DCM.git
```

Open `PCB_SensorBoard.PrjPcb` in Altium Designer. The Altium files are binary: git stores their versions
but shows no diffs.

## Author

**Aleksandra Popova**
