# Design Notes — NVIDIA TB500C Carrier Board Redesign

## Stackup & Via Strategy

The board uses a multilayer stackup with several via classes defined to manage signal integrity and manufacturability:

| Via Type | Description |
|----------|-------------|
| `COMP_VIA` | Standard component via |
| `COMP_VIA_BLIND` | Blind via for component connections |
| `COMP_VIA_PWR` | Power net via |
| `COMP_VIA_COVER_BOT` | Via with bottom cover (plug/fill) |
| `COMP_VIA_BLIND_COVER_BOT` | Blind via with bottom cover |
| `COMP_VIA_DEFAULT` / `COMP_VIA_CVB` | Default class assignments |

**Back-drill** information is captured in [`data/drill/`](../data/drill/) to reduce via stub effects on high-speed signals.

---

## Layer Definitions

### Signal & Power Layers
Standard signal and power plane layers as defined in the Cadence Allegro stackup.

### Custom / Documentation Layers

| Layer Name | Purpose |
|------------|---------|
| `SKILL_LAYER` | General skill/script-driven annotation |
| `SKILL_LAYER_VOIDCHECK` | Automated void check output |
| `BOTTOM_THIEVING_KEEPOUT` | Prevents copper thieving in controlled regions on bottom side |
| `COPLANARITY_TOP` | Identifies top-side regions with coplanarity requirements |
| `CUTOUT_OL` | Board cutout outlines |
| `CUS_SILK` | Custom silkscreen annotations |

---

## Placement Decisions

- **Key connector:** Placed on **top side** for FT (functional test) boards; placed on **bottom side** for wafer sort boards. This dual-configuration requirement was a key layout constraint.
- **BGA components** (UFP UP5000, 010717A): Placed with via fanout optimized for the blind/buried via stackup.
- **Critical flatness vias:** Both top and bottom sides have dedicated identification layers for vias where surface flatness is critical to probe contact.

---

## Signal Integrity Notes

### High-Speed Bus Groups

| Bus | Width | Notes |
|-----|-------|-------|
| UVS256 | 256-bit | High-frequency, length-matched |
| UVS64 | 64-bit | Length-matched across 4 channel groups |
| SP31 | — | Mixed signal bus with dedicated cal/HV lines |

### Key Nets
- `1.8V_32KHZ_SUPPLY` — Low-voltage clock supply; routed with careful separation
- `VDD_CPU_GND_SENSE` — CPU power ground sense; Kelvin routing applied
- `ADC_IN_P / ADC_IN_N` — Differential ADC inputs; matched-length pair

---

## QA & Verification

- Initial QA schematics and netlist cross-check performed against OrCAD source
- Void checks run via `SKILL_LAYER_VOIDCHECK` automation layer
- Netlist imported and verified in Allegro against schematic `nvidia-3049060-tb500c-cp-sch-10`
