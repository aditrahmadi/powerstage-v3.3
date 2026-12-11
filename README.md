# Powerstage v3.3: Shutdown-Circuit Power Stage

> A compact 2-layer power-stage PCB for the **Arjuna EV UGM** Formula SAE electric car (Generation 13), designed in Autodesk EAGLE. Part of the car's safety shutdown system, working alongside the BSPD.

![Powerstage v3.3 3D render](images/3d-top.png)

## Overview

The board has **five latching channels, one each for IMD, BMS, VCU, BSPD and PRECH**. Every channel has its own MOSFET latch logic, status LED and relay, and the channels combine to drive the **SDC (shutdown circuit)** output. Dedicated terminals bring in the safety inputs, the 12 V supply and reset, and send out TS and SDC signals plus dash LED outputs.

## Design highlights

- **Five identical latch channels** (IMD, BMS, VCU, BSPD, PRECH) so each fault source latches independently.
- **MOSFET switching logic** built mostly from AO3404 N-channel devices.
- **DPDT relay** (TE 3-1462039-8) as the isolated switching element.
- **Transient protection** with a bidirectional TVS diode on the supply.
- **Status LEDs** for fast debugging on the bench.
- **2-layer board**, 1.57 mm FR-4, about 80 components.
- Complete **fabrication package**: Gerbers, drill file and assembly (pick-and-place) files.

## Repository contents

| Path | Contents |
|---|---|
| `hardware/Powerstage v3.3.sch` | EAGLE schematic |
| `hardware/Powerstage v3.3.brd` | EAGLE board layout |
| `hardware/PWRSTAGE_G13_GERBERS/` | Gerbers, drill and assembly files (a contact number was removed from the bottom silkscreen for privacy) |
| `images/` | 3D renders (bare board; component models are not included in the EAGLE source) |

![Angled view](images/3d-angled.png)

## Tools

Autodesk EAGLE · KiCad (3D render) · Gerber / Excellon output

## My role

Designed the schematic and PCB layout and prepared the fabrication files, as part of my work in the Safety System subdivision at Arjuna EV UGM.
