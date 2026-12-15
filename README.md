<div align="center">

<img src="documentation/images/academic-cover.svg" alt="Indian Institute of Information Technology Manipur — Design and Development of a 74139 Dual 2-to-4 Decoder PCB" width="960">

# Design and Development of a 74139 Dual 2-to-4 Decoder PCB

**A Two-Layer PCB Design for Testing the 74LS139 Dual 2-to-4 Line Decoder**

*Indian Institute of Information Technology Manipur (IIIT Manipur) · Department of Electrical Engineering · B.Tech CSE (First Semester, 2026–2027)*

[![EDA](https://img.shields.io/badge/EDA-KiCad%2010.0-1f6feb)](hardware/kicad/)
[![IC](https://img.shields.io/badge/IC-74LS139%20(DIP--16)-2ea043)](#7-component-overview)
[![PCB](https://img.shields.io/badge/PCB-2--Layer%20FR4-0969da)](#11-design-specifications)
[![Design Status](https://img.shields.io/badge/Design-Designed%20Only-6e7781)](#13-design-status-and-validation)
[![Manufacturing](https://img.shields.io/badge/Manufacturing-Not%20Manufactured-d1242f)](#13-design-status-and-validation)
[![Testing](https://img.shields.io/badge/Physical%20Testing-Not%20Performed-d1242f)](#13-design-status-and-validation)
[![ERC/DRC](https://img.shields.io/badge/ERC%20%26%20DRC-Not%20Verified-bf8700)](#13-design-status-and-validation)

</div>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Academic Information](#2-academic-information)
3. [Problem Statement and Motivation](#3-problem-statement-and-motivation)
4. [Project Objectives](#4-project-objectives)
5. [Learning Outcomes](#5-learning-outcomes)
6. [Hardware Architecture](#6-hardware-architecture)
7. [Component Overview](#7-component-overview)
8. [Schematic Design](#8-schematic-design)
9. [PCB Layout and Design](#9-pcb-layout-and-design)
10. [PCB 3D Visualization](#10-pcb-3d-visualization)
11. [Design Specifications](#11-design-specifications)
12. [Repository Structure](#12-repository-structure)
13. [Design Status and Validation](#13-design-status-and-validation)
14. [Known Design Observations](#14-known-design-observations)
15. [Challenges Encountered](#15-challenges-encountered)
16. [Future Improvements](#16-future-improvements)
17. [Acknowledgment](#17-acknowledgment)
18. [License and Usage](#18-license-and-usage)

---

## 1. Project Overview

**Objective:** To design a two-layer PCB for testing the 74139 dual two-to-four decoder IC.

This repository documents an undergraduate first-semester Electrical Circuit project (`74139-dual-decoder-pcb`) created in **KiCad 10.0**. The circuit is centered on the `74LS139` integrated circuit, which houses **two independent 2-to-4 line decoders** (`U1A` and `U1B`) inside a single 16-pin DIP package. Each decoder unit accepts an active-low enable signal and two binary select inputs to drive four active-low outputs. The board design combines the IC with through-hole pin headers, a decoupling capacitor footprint, and eight series resistor-LED indicator stages intended to make decoded output states visually observable.

> [!NOTE]
> **Intended Function vs. Verified Status:** This repository preserves the original KiCad coursework files completed in **November 2026**. The board has **not** been manufactured, assembled, powered, or physically tested, and no ERC/DRC verification reports exist. Verified technical observations—including schematic wiring defects that require correction prior to fabrication—are documented honestly in [Section 13](#13-design-status-and-validation) and [Section 14](#14-known-design-observations).

---

## 2. Academic Information

| Parameter | Details |
| :--- | :--- |
| **Institution** | Indian Institute of Information Technology Manipur (IIIT Manipur) |
| **Department** | Electrical Engineering |
| **Degree / Course** | B.Tech CSE |
| **Semester** | First Semester |
| **Academic Year** | 2026–2027 |
| **Subject** | Electrical Circuit |
| **Project Title** | Design and Development of a 74139 Dual 2-to-4 Decoder PCB |
| **Project Type** | Individual Academic Project |
| **Submitted By** | Sudhanshu Kumar |
| **Project Supervisor** | Dr. D. Neelamegam |
| **Completion Date** | November 2026 |
| **Repository Name** | `74139-dual-decoder-pcb` |

---

## 3. Problem Statement and Motivation

### Problem Statement
Testing combinational logic ICs such as the `74LS139` on a temporary breadboard often introduces loose jumper contacts, inconsistent wiring across eight indicator channels, and difficulty repeating input-output verification cleanly. Designing a dedicated printed circuit board organizes the IC, input headers, indicator resistors/LEDs, and output headers onto a single structured hardware platform.

### Motivation
To learn practical digital electronics, schematic design, and PCB layout using KiCad during the first semester of undergraduate engineering study.

---

## 4. Project Objectives

1. **Circuit Capture:** Capture the schematic of a `74LS139` dual 2-to-4 decoder test circuit using multi-unit symbols, passive indicators, and header interfaces in KiCad.
2. **Footprint Mapping:** Associate standard through-hole footprints (`DIP-16`, axial resistors, 5 mm LEDs, disc capacitor, and `2.54 mm` pin headers) with schematic symbols.
3. **Two-Layer PCB Layout:** Arrange component placement, define board boundaries (`Edge.Cuts`), and route copper interconnections on a two-layer board.
4. **Documentation Integrity:** Organize all KiCad sources, Bill of Materials (BOM), and historical exports cleanly with transparent engineering notes.

---

## 5. Learning Outcomes

Through designing this coursework project, the following foundational hardware-engineering concepts were explored:

- **Combinational Logic:** Understanding the dual 2-to-4 line decoder architecture, active-low enable gating, and active-low output signaling in the `74LS139` family.
- **Schematic Design:** Working with KiCad's schematic editor (`eeschema`), multi-unit IC representation (`U1A`, `U1B`, `U1C`), and power flags.
- **Component Footprints:** Selecting appropriate through-hole pad geometries, drill sizes, and silkscreen orientations for lab-friendly assembly.
- **PCB Placement & Routing:** Managing trace clearances, component spacing, and two-layer board geometry in KiCad's PCB editor (`pcbnew`).
- **Engineering Documentation & Git:** Structuring hardware design repositories cleanly without losing design history.

---

## 6. Hardware Architecture

### 6.1 Dual 2-to-4 Decoder Concept (74LS139)

The `74LS139` contains two independent 1-of-4 decoders sharing only `VCC` (pin 16) and `GND` (pin 8). In standard `74LS139` operation (per device datasheet conventions; **not bench-tested in this project**), each decoder section operates according to the following truth table:

| Enable (`E`) | Select `A1` | Select `A0` | `O0` | `O1` | `O2` | `O3` | Active Output |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `H` (`1`) | `X` | `X` | `H` | `H` | `H` | `H` | All outputs disabled (`HIGH`) |
| `L` (`0`) | `L` (`0`) | `L` (`0`) | **`L`** | `H` | `H` | `H` | `O0` active (`LOW`) |
| `L` (`0`) | `L` (`0`) | `H` (`1`) | `H` | **`L`** | `H` | `H` | `O1` active (`LOW`) |
| `L` (`0`) | `H` (`1`) | `L` (`0`) | `H` | `H` | **`L`** | `H` | `O2` active (`LOW`) |
| `L` (`0`) | `H` (`1`) | `H` (`1`) | `H` | `H` | `H` | **`L`** | `O3` active (`LOW`) |

> [!IMPORTANT]
> **Conceptual Architecture Diagram:** The diagram below illustrates the **intended system block architecture** of the decoder testing board. It is a conceptual overview and **not** a verified electrical connection diagram (see [Section 14](#14-known-design-observations) for discrepancies in the current files).

```mermaid
flowchart LR
    PWR["Power Input Header (J3) & Decoupling (C1)"] --> IC["74LS139 Dual Decoder IC (U1, DIP-16)"]
    IN_A["Decoder A Inputs Header (J2)"] --> U1A["Unit A: Pins 1-7"]
    IN_B["Decoder B Inputs Header (J1)"] --> U1B["Unit B: Pins 9-15"]
    IC --- U1A
    IC --- U1B
    U1A --> IND_A["Resistors R1-R4 & LEDs D1-D4"]
    U1B --> IND_B["Resistors R5-R8 & LEDs D5-D8"]
    U1A --> OUT_A["Intended Outputs Header A (J4)"]
    U1B --> OUT_B["Intended Outputs Header B (J5)"]
```

### 6.2 Intended Board Subsystems

| Subsystem | Designators | Intended Role on Board |
| :--- | :--- | :--- |
| **Core Logic IC** | `U1` (`74LS139`) | Dual 2-to-4 active-low decoder (`U1A` pins 1–7, `U1B` pins 9–15, power pins 8 & 16) |
| **Power & Decoupling** | `J3`, `C1` | 2-pin external DC power header (`+5V` label in schematic, not verified) and local decoupling capacitor |
| **Input Interfaces** | `J2`, `J1` | 3-pin headers intended to supply enable (`E`) and select lines (`A0`, `A1`) to `U1A` and `U1B` |
| **Visual Output Stage** | `R1`–`R8`, `D1`–`D8` | Eight current-limiting resistors in series with 5 mm LEDs (`D1`–`D4` for `U1A`; `D5`–`D8` for `U1B`) |
| **Output Breakout Headers** | `J4`, `J5` | 4-pin headers intended to expose decoded outputs for external probing *(wiring review needed; see Section 14)* |

---

## 7. Component Overview

All **23 components** are through-hole parts extracted verbatim from [`documentation/bom/PCB_BOM.csv`](documentation/bom/PCB_BOM.csv), [`hardware/kicad/PCB.kicad_sch`](hardware/kicad/PCB.kicad_sch), and [`hardware/kicad/PCB.kicad_pcb`](hardware/kicad/PCB.kicad_pcb). Unspecified values are intentionally preserved as **Not specified**.

| Ref | Qty | Component / Designation | Recorded Value | Footprint | Pad Drill / Size (mm) | Notes / Ratings |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| `U1` | 1 | Dual 2-to-4 Decoder IC (`74LS139`) | `74LS139` | `Package_DIP:DIP-16_W7.62mm` | `0.80` / `1.60` | Datasheet URL: TI `sn74ls139a.pdf`; exact MPN **Not specified** |
| `R1`–`R8` | 8 | Axial Through-Hole Resistors | `R` *(Not specified)* | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | `0.80` / `1.60` | Resistance (Ω) & power rating **Not specified** |
| `D1`–`D8` | 8 | 5 mm Through-Hole LEDs | `LED` *(Not specified)* | `LED_THT:LED_D5.0mm` | `0.90` / `1.80` | LED color, $V_F$, & current rating **Not specified** |
| `C1` | 1 | Disc Capacitor | `C` *(Not specified)* | `Capacitor_THT:C_Disc_D3.0mm_W1.6mm_P2.50mm` | `0.80` / `1.60` | Capacitance & voltage rating **Not specified** |
| `J1` | 1 | 3-Pin Vertical Header | `Conn_01x03` | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` | `1.00` / `1.70` | `2.54 mm` pitch |
| `J2` | 1 | 3-Pin Keyed Fan Header | `Conn_01x03` | `Connector:FanPinHeader_1x03_P2.54mm_Vertical` | `1.02` / `2.03×1.73` | `2.54 mm` pitch |
| `J3` | 1 | 2-Pin Vertical Header | `Conn_01x02` | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | `1.00` / `1.70` | `2.54 mm` pitch |
| `J4`, `J5` | 2 | 4-Pin Keyed Fan Headers | `Conn_01x04` | `Connector:FanPinHeader_1x04_P2.54mm_Vertical` | `1.02` / `2.03×1.73` | Includes 1× `1.10 mm` NPTH keying hole each |

---

## 8. Schematic Design

### 8.1 Schematic Capture Summary
- **Source File:** [`hardware/kicad/PCB.kicad_sch`](hardware/kicad/PCB.kicad_sch) (KiCad 10.0 `eeschema`, format version `20260306`).
- **Title Block Metadata:** Title `" PCB for testing the 74139 dual two-to-four decoder IC."`, Date `05/11/2026`, Revision `V1`, A4 sheet.
- **Methodology:** `U1` (`74LS139`) is divided into three schematic units: `U1A` (Unit 1, pins 1–7), `U1B` (Unit 2, pins 9–15), and `U1C` (Unit 3, `VCC` pin 16 and `GND` pin 8). A `PWR_FLAG` (`#FLG01`) and `GND` power symbols (`#PWR01`–`#PWR04`) are placed on the sheet.

### 8.2 Schematic View

<div align="center">
  <img src="documentation/images/schematic.png" alt="KiCad Schematic Capture of 74LS139 Dual 2-to-4 Decoder PCB" width="900">
  <br>
  <sub><b>Figure 1:</b> Full A4 schematic exported read-only from <code>hardware/kicad/PCB.kicad_sch</code> using KiCad 10.0.8. Note the <code>#PWR04</code> (<code>GND</code>) symbol at the bottom-right bus and schematic text labels reviewed in Section 14.</sub>
</div>

---

## 9. PCB Layout and Design

### 9.1 Physical Layout Methodology
- **Source File:** [`hardware/kicad/PCB.kicad_pcb`](hardware/kicad/PCB.kicad_pcb) (KiCad 10.0 `pcbnew`, format version `20260206`).
- **Placement & Routing:** All 23 through-hole footprints are mounted on the top layer (`F.Cu`) inside a rectangular `136.50 × 103.50 mm` board outline (`Edge.Cuts`). The `DIP-16` IC (`U1`) sits centrally, flanked by input/power headers (`J1`, `J2`, `J3`, `J4`, `J5`) and two fanned indicator banks (`R1`–`R4`/`D1`–`D4` and `R5`–`R8`/`D5`–`D8`). Routing uses `0.2 mm` copper tracks primarily on `F.Cu` (`133` segments), with a single `0.1131 mm` segment on `B.Cu`, `0` vias, and `0` copper zones.

### 9.2 PCB 2D Layout View

<div align="center">
  <img src="documentation/images/pcb-layout.png" alt="2D PCB Layout showing Front Copper, Pads, Silkscreen, and Edge Cuts" width="840">
  <br>
  <sub><b>Figure 2:</b> 2D board layout exported read-only from <code>hardware/kicad/PCB.kicad_pcb</code> displaying <code>Edge.Cuts</code> (<code>136.50 × 103.50 mm</code>), copper tracks (<code>F.Cu</code> / <code>B.Cu</code>), pads, silkscreen designators, and fabrication outlines.</sub>
</div>

---

## 10. PCB 3D Visualization

<div align="center">
  <img src="documentation/images/pcb-3d.png" alt="3D Raytraced PCB View of the 74LS139 Dual 2-to-4 Decoder Testing Board" width="880">
  <br>
  <sub><b>Figure 3:</b> High-quality 3D perspective render generated read-only via <code>kicad-cli pcb render</code> from unmodified <code>hardware/kicad/PCB.kicad_pcb</code>, showing the through-hole <code>DIP-16</code> IC, axial resistors, 5 mm LEDs, disc capacitor, and vertical headers.</sub>
</div>

---

## 11. Design Specifications

All parameters below are verified directly from [`hardware/kicad/PCB.kicad_pcb`](hardware/kicad/PCB.kicad_pcb) and [`hardware/kicad/PCB.kicad_pro`](hardware/kicad/PCB.kicad_pro):

| Specification | Verified Value |
| :--- | :--- |
| **EDA Tool & Version** | KiCad `10.0` (`eeschema` / `pcbnew` `10.0.8`) |
| **Board Dimensions** | `136.50 × 103.50 mm` (`Edge.Cuts` rect from `(95.25, 16)` to `(231.75, 119.5)`) |
| **Board Layer Count** | `2` signal copper layers (`F.Cu`, `B.Cu`) |
| **Substrate & Thickness** | FR4 core (`1.51 mm` dielectric, $\varepsilon_r = 4.5$), `1.60 mm` total nominal board thickness |
| **Copper & Mask Stackup** | `0.035 mm` (`1 oz`) outer copper per side, `0.01 mm` top/bottom solder mask, finish: `None` |
| **Component Technology** | `23` through-hole (THT) components (`0` SMD parts) |
| **Track Widths & Lengths** | `0.20 mm` uniform width (`133` `F.Cu` segments totaling `921.28 mm`; `1` `B.Cu` stub `0.1131 mm`) |
| **Vias & Copper Zones** | `0` vias; `0` filled/unfilled copper zones in `PCB.kicad_pcb` |
| **Design Rule Clearances** | Default netclass `0.20 mm` clearance / `0.20 mm` min track width / `0.50 mm` copper-to-edge rule |
| **Drill Holes** | `66` plated through-holes (`0.80–1.02 mm`), `2` non-plated keying holes (`1.10 mm` on `J4`/`J5`), `0` corner mounting holes |
| **Operating Voltage / Current** | Schematic text indicates `+5V`; verified operating ratings **Not verified** |

---

## 12. Repository Structure

```text
74139-dual-decoder-pcb/
├── README.md                                  # Primary project & academic portfolio documentation
├── .gitignore                                 # Excludes OS clutter, KiCad backups, .kicad_prl, and local duplicates
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── design-review.md                   # Template for tracking circuit/layout review items
├── hardware/
│   ├── kicad/                                 # Canonical KiCad 10 project files (kept together)
│   │   ├── PCB.kicad_pro
│   │   ├── PCB.kicad_sch
│   │   └── PCB.kicad_pcb
│   └── legacy-revisions/                      # Earlier superseded KiCad files preserved for reference
│       ├── PCB Editor.kicad_pcb
│       ├── PCB Editor.kicad_pro
│       └── PCB NEW.kicad_pro
├── fabrication/
│   └── legacy-unverified-exports/             # Outdated Nov 2026 Gerbers (not for fabrication)
│       ├── pcb-v1-185x122mm/                  # Nov 16 19:59 export (185.05 × 122.55 mm outline)
│       └── pcb-editor-185x122mm/              # Nov 15 23:30 export from PCB Editor.kicad_pcb
└── documentation/
    ├── bom/
    │   └── PCB_BOM.csv                        # Original semicolon-delimited Bill of Materials
    ├── images/
    │   ├── academic-cover.svg                 # Institutional & project typography cover banner
    │   ├── schematic.png                      # Read-only schematic export
    │   ├── pcb-layout.png                     # Read-only 2D PCB layout export
    │   └── pcb-3d.png                         # Read-only 3D PCB render
    └── project-report/
        └── design-overview.md                 # Academic project report & technical audit summary
```

### Repository Contents Index

| Directory / File | Purpose |
| :--- | :--- |
| [`hardware/kicad/`](hardware/kicad/) | Active canonical KiCad project (`PCB.kicad_pro`, `PCB.kicad_sch`, `PCB.kicad_pcb`) kept in one folder to preserve sheet/netlist links |
| [`hardware/legacy-revisions/`](hardware/legacy-revisions/) | Earlier superseded project iterations (`PCB Editor.*`, `PCB NEW.*`) preserved without altering history |
| [`documentation/bom/PCB_BOM.csv`](documentation/bom/PCB_BOM.csv) | Original 23-part Bill of Materials (unspecified values preserved without fabrication assumptions) |
| [`documentation/project-report/design-overview.md`](documentation/project-report/design-overview.md) | Concise academic report and engineering audit notes |
| [`documentation/images/`](documentation/images/) | Academic cover SVG and read-only schematic, 2D layout, and 3D render PNGs |
| [`fabrication/legacy-unverified-exports/`](fabrication/legacy-unverified-exports/) | Archived Gerber/drill exports that predate the final PCB outline (**not for manufacturing**) |
| [`.github/ISSUE_TEMPLATE/design-review.md`](.github/ISSUE_TEMPLATE/design-review.md) | Issue template for tracking hardware verification and datasheet review items |

---

## 13. Design Status and Validation

| Verification / Milestone | Current Status | Notes |
| :--- | :--- | :--- |
| **PCB Design** | Created in KiCad (`10.0`) | Schematic and two-layer board captured in November 2026 |
| **Manufacturing** | **Not manufactured** | No physical PCB fabricated |
| **Physical Testing** | **Not performed** | No breadboard or PCB bench measurements recorded |
| **ERC / DRC Verification** | **Not verified** | No KiCad ERC or DRC report files exist in the repository |
| **Fabrication Readiness** | **Not established** | Must resolve documented schematic/net issues and re-export Gerbers first |

---

## 14. Known Design Observations

> [!WARNING]
> **Engineering Review Required Before Fabrication:** To preserve academic coursework integrity, the original schematic and PCB files are kept unmodified. Direct inspection of [`hardware/kicad/PCB.kicad_sch`](hardware/kicad/PCB.kicad_sch) and [`hardware/kicad/PCB.kicad_pcb`](hardware/kicad/PCB.kicad_pcb) identified the following technical issues that must be corrected before manufacturing:

| # | Observation | Affected Files / Components | Engineering Impact |
| :-: | :--- | :--- | :--- |
| **1** | **Power Bus Merged with `GND` (`#PWR04`)** | `PCB.kicad_sch`, `PCB.kicad_pcb` (`J3.1`, `U1.16`, `C1.1`, `D1`–`D8` anodes) | A `power:GND` symbol (`#PWR04`) terminates the intended `+5V` bus, shorting `VCC` (`U1.16`), `C1.1`, `J3.1`, and all LED anodes onto the `GND` net. |
| **2** | **Output Headers Wired to `GND` Bus** | `J4` (pins 1–4), `J5` (pins 1–4) | All pins of both 4-pin output headers connect to the vertical `GND`/power bus instead of decoder outputs `O0`–`O3`. |
| **3** | **Enable Pin & Label Mismatches** | `U1.15` (`2E`), `J1`, `J2`, `J3` | `U1.15` (`2E`) and `J1.3` are tied onto the `#PWR04` (`GND`) bus; schematic text labels (`J1 Power In`, `Decoder-2 Inputs`, `Decoder-3 Inputs`, `G1`/`G2`/`A1`/`A0`) do not align with the wired IC pins. |
| **4** | **Unspecified Component Values** | `R1`–`R8`, `C1`, `D1`–`D8`, `U1` | Resistors, capacitor, and LEDs carry generic placeholders (`R`, `C`, `LED`); exact Ohms, wattage, capacitance, LED specs, and IC MPN are **Not specified**. |
| **5** | **Outdated Gerbers & Minimal `B.Cu` Routing** | `fabrication/legacy-unverified-exports/`, `PCB.kicad_pcb` | `PCB.kicad_pcb` has `0` copper zones and only a `0.1131 mm` `B.Cu` stub; archived Gerbers use an older `185.05 × 122.55 mm` outline and do not match the `136.50 × 103.50 mm` board. |

---

## 15. Challenges Encountered

- **Learning KiCad:** Becoming familiar with schematic capture, symbol/footprint pairing, net inspection, and PCB layout rules from scratch in KiCad 10.0.
- **Understanding IC Pin Connections:** Interpreting the `74LS139` multi-unit representation (`U1A`, `U1B`, `U1C`), active-low enable/output conventions, and header mapping.
- **Designing the PCB Layout:** Positioning 23 through-hole parts cleanly, managing non-crossing `F.Cu` traces within board dimensions, and organizing fabrication exports.

---

## 16. Future Improvements

1. **Schematic & Datasheet Review:** Audit every pin of `U1A`, `U1B`, `U1C`, and headers `J1`–`J5` against the `74LS139` datasheet.
2. **Resolve Electrical Defects:** Replace `#PWR04` with a proper `+5V` power port separated from `GND`, connect `J4`/`J5` to decoded outputs `O0`–`O3`, wire `U1.15` (`2E`) cleanly to its control header, and correct schematic text annotations.
3. **Specify Component Values:** Define exact resistor values (`R1`–`R8`), decoupling capacitance (`C1`), LED color/ratings (`D1`–`D8`), and IC manufacturer part number across schematic, PCB, and BOM.
4. **Run ERC & DRC:** Execute KiCad Electrical Rules Check and Design Rule Check and archive clean reports.
5. **Enhance Two-Layer PCB Layout:** Add ground pours (`B.Cu` / `F.Cu`), descriptive board silkscreen labels (`+5V`, `GND`, `E`, `A0`, `A1`, `Y0`–`Y3`), and corner mounting holes.
6. **Fabricate & Test:** Regenerate verified Gerber/drill files only after validation, manufacture the PCB, assemble components, and document bench test results.

---

## 17. Acknowledgment

Sincere thanks to **Dr. D. Neelamegam**, Project Supervisor, Department of Electrical Engineering, **Indian Institute of Information Technology Manipur (IIIT Manipur)**, for guidance and support during this First Semester Electrical Circuit coursework project.

Reference documentation consulted via KiCad library metadata: Texas Instruments `SN74LS139A` Dual 2-to-4 Decoder Datasheet (`sn74ls139a.pdf`) and KiCad 10.0 EDA Suite.

---

## 18. License and Usage

No open-source license file (`LICENSE`) is currently included in this repository because institutional coursework ownership and public relicensing permissions remain unconfirmed.

- **Third-Party Library Terms:** The KiCad schematic and PCB files reference standard symbols and footprints from KiCad's official libraries, which are distributed under **CC-BY-SA 4.0 with the KiCad Electronic Design Exception**. That exception waives ShareAlike obligations for electronic designs (`schematic`, `pcb`, and generated files) provided standalone KiCad library collections are not redistributed.
- **Copyright Notice:** All original project work is by **Sudhanshu Kumar** (IIIT Manipur, November 2026). Confirm institutional and author permissions before reusing, modifying, or publishing derivatives.
