# 12V LDO Voltage Regulator PCB

## Overview

A two-layer power regulation PCB designed in Altium Designer as a hands-on electrical engineering learning project. The circuit is designed to regulate power from a 5S lithium-ion battery pack to a nominal 12V DC output.

## Design Specifications

| Parameter | Specification |
|---|---|
| Target output voltage | 12V DC |
| Design input current | Up to 100mA |
| Voltage regulator | MIC29300-12WU |
| Fuse rating | 200mA |
| Input capacitor | 100nF |
| Output capacitor | 10µF |
| PCB layers | 2 |
| Design software | Altium Designer |

## Key Features

- Low-dropout linear voltage regulation
- Input overcurrent protection using a fuse
- LED power indication
- Dedicated bottom-layer ground plane
- Thermal vias for regulator heat dissipation

## Skills Developed

- Electronic component selection and datasheet interpretation
- Schematic capture and electrical rule checking
- PCB footprint verification
- Component placement and copper trace routing
- Ground plane and thermal via implementation
- Design rule checking and troubleshooting

## Project Status

The schematic and PCB layout have been developed, with no short circuits or unrouted nets reported in the latest confirmed design rule check.

Physical fabrication, functional testing and final manufacturing verification have not yet been completed.

## 3D PCB Model
![3D PCB Model](pcb-3d.png)

## Circuit Schematic
![Circuit Schematic](schematic.png)

## PCB Layout
![PCB Layout](pcb-layout.png)
