# 74139 Dual 2-to-4 Decoder PCB

> A first-semester academic project documenting the schematic and two-layer PCB design of a 74139 Dual 2-to-4 Decoder using KiCad.

![Design Status](https://img.shields.io/badge/Design%20Status-Designed%20Only-blue)
![Manufacturing](https://img.shields.io/badge/Manufacturing-Not%20Manufactured-lightgrey)
![Physical Testing](https://img.shields.io/badge/Physical%20Testing-Not%20Performed-lightgrey)
![EDA](https://img.shields.io/badge/EDA-KiCad%2010.0-informational)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Academic Information](#academic-information)
- [Project Motivation](#project-motivation)
- [Learning Objectives](#learning-objectives)
- [Hardware Overview](#hardware-overview)
- [Design Images](#design-images)
- [Design Status](#design-status)
- [Known Design Observations](#known-design-observations)
- [Repository Contents](#repository-contents)
- [Challenges](#challenges)
- [Future Improvements](#future-improvements)
- [Acknowledgment](#acknowledgment)
- [License](#license)

---

## Project Overview

**Objective:** To design a two-layer PCB for testing the 74139 dual two-to-four decoder IC.

The `74LS139` integrates two independent 2-to-4 line decoders (`U1A` and `U1B`) inside a single 16-pin DIP package. Each decoder unit provides an active-low enable input (`E`), two binary select inputs (`A0`, `A1`), and four active-low decoded outputs (`O0`–`O3`). The schematic and layout pair the IC with through-hole pin headers, a decoupling capacitor footprint, and eight LED-resistor indicator channels intended to display decoded output states visually.

> **Intended Purpose vs. Demonstrated Results:** This repository preserves and documents the original first-semester KiCad coursework files completed in November 2026. The design has **not** been fabricated, assembled, powered, or physically tested, and no Electrical Rules Check (ERC) or Design Rule Check (DRC) reports exist. Several wiring and export discrepancies observed in the preserved files are documented transparently under [Known Design Observations](#known-design-observations).

---

## Academic Information

| Field | Details |
| :--- | :--- |
| **Author** | Sudhanshu Kumar |
| **Institution** | Indian Institute of Information Technology Manipur (IIIT Manipur) |
| **Department** | Electrical Engineering |
| **Degree / Course** | B.Tech CSE |
| **Semester** | First Semester |
| **Academic Year** | 2026–2027 |
| **Subject** | Electrical Circuit |
| **Project Type** | Individual academic project |
| **Supervisor** | Dr. D. Neelamegam |
| **Completion Date** | November 2026 |

---

## Project Motivation

To learn practical digital electronics, schematic design, and PCB layout using KiCad.

---

## Learning Objectives

- Understanding the `74LS139` dual 2-to-4 decoder IC and active-low digital logic.
- Learning digital-electronics schematic design in KiCad.
- Understanding component footprints for standard through-hole parts.
- Learning PCB component placement and trace routing.
- Exploring two-layer PCB design in KiCad.
- Learning basic hardware-project documentation and Git version control.

*(These represent the coursework learning objectives rather than proof of physical testing or electrical validation.)*

---

## Hardware Overview

Only details directly verified from [`hardware/kicad/PCB.kicad_sch`](hardware/kicad/PCB.kicad_sch), [`hardware/kicad/PCB.kicad_pcb`](hardware/kicad/PCB.kicad_pcb), and [`documentation/bom/PCB_BOM.csv`](documentation/bom/PCB_BOM.csv) are listed below:

| Parameter | Verified Details |
| :--- | :--- |
| **Decoder IC** | `74LS139` (`U1`, Dual 1-of-4 Decoder, active-low outputs) |
| **IC Package / Footprint** | `Package_DIP:DIP-16_W7.62mm` (Through-hole) |
| **Component Count** | 23 through-hole components (`1` IC, `8` resistors, `8` LEDs, `1` capacitor, `5` headers) |
| **Passive / LED Specifications** | `R1`–`R8`: `R` *(Not specified)*; `C1`: `C` *(Not specified)*; `D1`–`D8`: `LED` *(Not specified)* |
| **Connectors** | `J1` (`1×3` header), `J2` (`1×3` fan header), `J3` (`1×2` header), `J4` & `J5` (`1×4` fan headers) |
| **Supply Voltage / Ratings** | Schematic text near `J3` says `+5V`; electrical ratings and power tests **Not verified** |
| **PCB Dimensions** | `136.50 × 103.50 mm` (`Edge.Cuts` outline in `PCB.kicad_pcb`) |
| **Copper Layers & Stackup** | 2 copper layers (`F.Cu`, `B.Cu`), `1.6 mm` FR4 stackup (`0.035 mm` outer copper, finish `None`) |
| **Copper Routing** | `133` track segments on `F.Cu` (`0.2 mm` width), `1` stub segment (`0.1131 mm`) on `B.Cu`, `0` vias, `0` zones |
| **Drills & Mounting Holes** | `66` PTH holes, `2` NPTH alignment holes (within `J4`/`J5` headers), `0` corner mounting holes |
| **Design Software** | KiCad `10.0` (`eeschema` / `pcbnew` `10.0.8`) |

---

## Design Images

All visuals below were exported directly in read-only mode from the unmodified KiCad design files in [`hardware/kicad/`](hardware/kicad/):

### Schematic View
![Schematic View](documentation/images/schematic.png)

### PCB 2D Layout View
![PCB 2D Layout View](documentation/images/pcb-layout.png)

### PCB 3D View
![PCB 3D View](documentation/images/pcb-3d.png)

---

## Design Status

| Milestone / Check | Current Status |
| :--- | :--- |
| **Design Status** | Designed only (preserved original coursework files) |
| **Manufacturing Status** | Not manufactured |
| **Physical Testing** | Not performed |
| **Electrical Validation (ERC / DRC)** | Not verified (no ERC/DRC report files present) |
| **Fabrication Readiness** | **Not established** — engineering review required prior to manufacturing |

---

## Known Design Observations

An inspection of the existing schematic, PCB layout, and historical exports identified the following technical issues requiring engineering review (preserved untouched per academic documentation integrity):

1. **Supply Bus Merged with `GND` (`#PWR04`):** In [`hardware/kicad/PCB.kicad_sch`](hardware/kicad/PCB.kicad_sch), the vertical supply bus connected to `J3.1`, `U1.16 (VCC)`, `C1.1`, and LED anodes (`D1`–`D8` pin 2) terminates at a `power:GND` symbol (`#PWR04`), merging the intended `+5V` rail into `GND` across both the schematic and PCB.
2. **Output Headers (`J4`, `J5`) Connected to `GND` Bus:** All pins of `J4` and `J5` are wired to the vertical power/`GND` bus rather than to the decoder output nets (`O0`–`O3`).
3. **Enable Pin & Label Mismatches:** `U1.15` (`2E`) and `J1.3` both connect to the merged `#PWR04` (`GND`) net, and several schematic text annotations (`J1 Power In`, `Decoder-2 Inputs`, `Decoder-3 Inputs`, `G1`/`G2`/`A1`/`A0`) do not match the actual IC pin numbers wired.
4. **Generic BOM Values:** Resistors `R1`–`R8`, capacitor `C1`, and LEDs `D1`–`D8` carry placeholder values (`R`, `C`, `LED`) without resistance, capacitance, or color ratings.
5. **Underutilized Bottom Layer & Unmatched Gerbers:** `PCB.kicad_pcb` contains zero copper zones and only one `0.1131 mm` trace stub on `B.Cu`. The archived Gerbers in [`fabrication/legacy-unverified-exports/`](fabrication/legacy-unverified-exports/) (`185.05 × 122.55 mm`) predate the final `136.50 × 103.50 mm` board outline and **must not** be sent for fabrication.

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`hardware/kicad/`](hardware/kicad/) | Canonical KiCad 10 project (`PCB.kicad_pro`, `PCB.kicad_sch`, `PCB.kicad_pcb`) kept together to preserve sheet/netlist links |
| [`hardware/legacy-revisions/`](hardware/legacy-revisions/) | Superseded earlier KiCad project variants (`PCB Editor.*`, `PCB NEW.*`) preserved for reference |
| [`documentation/bom/PCB_BOM.csv`](documentation/bom/PCB_BOM.csv) | Original semicolon-delimited Bill of Materials (unspecified values preserved as-is) |
| [`documentation/project-report/design-overview.md`](documentation/project-report/design-overview.md) | Structured academic project report and design audit summary |
| [`documentation/images/`](documentation/images/) | Read-only exported schematic, 2D PCB layout, and 3D board views |
| [`fabrication/legacy-unverified-exports/`](fabrication/legacy-unverified-exports/) | Outdated, unverified Nov 2026 Gerber and drill exports preserved separately from canonical design files |
| [`.github/ISSUE_TEMPLATE/design-review.md`](.github/ISSUE_TEMPLATE/design-review.md) | Issue template for logging schematic, layout, or documentation review items |

---

## Challenges

- Learning KiCad's schematic capture, symbol/footprint assignment, and PCB layout workflow.
- Understanding `74LS139` dual 2-to-4 decoder pin connections and multi-unit schematic symbols.
- Designing and routing the two-layer PCB layout within board boundaries.

---

## Future Improvements

- Review the schematic and PCB pin-by-pin against the `74LS139` datasheet.
- Resolve the `#PWR04` (`VCC`/`GND`) net conflict, `J4`/`J5` output header wiring, `U1.15` enable connection, and schematic text labels.
- Run and archive KiCad **ERC** and **DRC** verification reports.
- Verify and record exact resistor (`R1`–`R8`), decoupling capacitor (`C1`), and LED (`D1`–`D8`) component values and footprints.
- Improve two-layer routing / ground planes, add silkscreen pinout labels and mounting holes, and generate verified Gerber/drill files only after full validation.
- Manufacture, assemble, power-test, and document observed bench measurements.

---

## Acknowledgment

Acknowledgment to **Dr. D. Neelamegam**, Supervisor, Department of Electrical Engineering, IIIT Manipur, for academic supervision during this first-semester Electrical Circuit course project.

---

## License

Licensing for this repository is **pending confirmation of institutional coursework ownership and third-party library terms**. No open-source license file (`LICENSE`) is currently included.

- The schematic and PCB files reference standard symbols and footprints from KiCad's official libraries (licensed under CC-BY-SA 4.0 with the KiCad Electronic Design Exception, which permits independent licensing of electronic designs provided standalone library collections are not redistributed).
- Ownership and public relicensing rights for first-semester academic coursework must be confirmed before applying an MIT or other open-source license.
