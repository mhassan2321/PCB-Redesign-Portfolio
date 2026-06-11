# PCB Redesign Portfolio — NVIDIA TB500C Carrier Board

> **Role:** PCB Redesign Engineer  
> **Board:** NVIDIA TB500C Carrier Board (Part No. 3049060, Rev. 13)  
> **EDA Tool:** Cadence Allegro PCB Designer  
> **Linked Schematic:** OrCAD (`nvidia-3049060-tb500c-cp-sch-10`)

---

## Overview

This repository documents a full PCB redesign of the NVIDIA TB500C carrier board, a high-complexity, multilayer board used in functional test (FT) and wafer sort configurations. The work involved analyzing the existing board design, verifying signal integrity constraints, updating component placement, and ensuring routing compliance across a dense, high-speed layout.

The board features:
- **Multilayer stackup** with blind and buried vias
- **High-speed signal groups** including UVS64, UVS256, and SP31 buses
- **Mixed via types:** `COMP_VIA`, `COMP_VIA_BLIND`, `COMP_VIA_PWR`, `COMP_VIA_COVER_BOT`
- **Critical coplanarity constraints** on both top and bottom sides
- **Custom design layers** for thieving keepouts, coplanarity checks, and void verification

---

## Repository Structure

```
PCB-Redesign-Portfolio/
│
├── README.md                  ← You are here
│
├── images/
│   ├── placement/             ← Component placement screenshots (top & bottom)
│   ├── routing/               ← Signal and power routing layers
│   ├── keepout/               ← Keepout and constraint regions
│   ├── components/            ← Key component highlights
│   └── schematic/             ← Wire/schematic diagrams
│
├── data/
│   ├── netlist/               ← Signal netlist (Excel)
│   ├── pin-list/              ← Pin list / pinout reference (Excel)
│   └── drill/                 ← Drill data (back-drill, blind/buried via info)
│
└── docs/
    └── design-notes.md        ← Design decisions, constraints, and observations
```

---

## Board Highlights

### Placement
Component placement was optimized for both FT and wafer sort configurations. A key connector placement decision — top side for FT boards, bottom side for wafer sort boards — was maintained and documented.

See [`images/placement/`](images/placement/)

### Routing
Routing covers multiple signal integrity-critical nets including:
- **Power rails:** `VDD_CPU_GND_SENSE`, `1.8V_32KHZ_SUPPLY`
- **Differential pairs:** `ADC_IN_P / ADC_IN_N`
- **High-density buses:** UVS256 (64-bit wide), UVS64, SP31

See [`images/routing/`](images/routing/)

### Keepouts & Constraints
Custom keepout layers were defined for:
- Bottom thieving keepout (`BOTTOM_THIEVING_KEEPOUT`)
- Cutout outlines (`CUTOUT_OL`)
- Coplanarity-critical regions (`COPLANARITY_TOP`)
- Via flatness identification (top and bottom)

See [`images/keepout/`](images/keepout/)

### Drill Data
Back-drill and blind/buried via definitions are documented in the drill data files, reflecting the board's complex stackup requirements.

See [`data/drill/`](data/drill/)

---

## Key Components

| Reference | Library | Type |
|-----------|---------|------|
| UFP UP5000 (×4 channels) | `library-ufp-5000` | BGA |
| 010717A (BGA variant) | `010717a_3037290_bga` | BGA |
| 03002D passives | `3018170-nvidia-1` | Passive |
| 08632A | `library1` | IC |
| 09253B | Internal | IC |
| 03000G (52/62-pin) | `orcad_lib`, `library2` | Connector/IC |

---

## Netlist & Pin List

The netlist and pin list (Excel format) provide a full cross-reference of all signals, net names, and pin assignments. These were used to verify connectivity after layout changes.

See [`data/netlist/`](data/netlist/) and [`data/pin-list/`](data/pin-list/)

---

## Design Notes

Detailed design observations, constraint decisions, and layer definitions are documented in [`docs/design-notes.md`](docs/design-notes.md).

---

## About

This project was completed as part of a PCB redesign engineering role. All design files shown here are representative of the layout and analysis work performed. The `.brd` source file is a Cadence Allegro binary and is included for reference.

---

*Tools used: Cadence Allegro PCB Designer · OrCAD Schematic Capture · Microsoft Excel*
