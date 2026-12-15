# Academic Project Report: 74139 Dual 2-to-4 Decoder PCB

## 1. Project & Academic Metadata
- **Project Title:** 74139 Dual 2-to-4 Decoder PCB
- **Author:** Sudhanshu Kumar
- **Institution:** Indian Institute of Information Technology Manipur (IIIT Manipur)
- **Department:** Electrical Engineering
- **Degree / Course:** B.Tech CSE
- **Semester & Academic Year:** First Semester, 2026–2027
- **Subject:** Electrical Circuit
- **Supervisor:** Dr. D. Neelamegam
- **Project Type:** Individual academic project
- **Completion Date:** November 2026

## 2. Objective & Motivation
- **Objective:** To design a two-layer PCB for testing the 74139 dual two-to-four decoder IC.
- **Motivation:** To learn practical digital electronics, schematic design, and PCB layout using KiCad.

## 3. Verified Design Parameters
Extracted from [`../../hardware/kicad/PCB.kicad_sch`](../../hardware/kicad/PCB.kicad_sch), [`../../hardware/kicad/PCB.kicad_pcb`](../../hardware/kicad/PCB.kicad_pcb), and [`../bom/PCB_BOM.csv`](../bom/PCB_BOM.csv):

| Item | Verified Value |
| :--- | :--- |
| **EDA Software** | KiCad `10.0` (`eeschema` / `pcbnew` `10.0.8`) |
| **Primary IC** | `74LS139` (`U1`, `Package_DIP:DIP-16_W7.62mm`) |
| **Total Physical Components** | 23 THT components (`U1`, `R1`–`R8`, `D1`–`D8`, `C1`, `J1`–`J5`) |
| **Component Values** | `R1`–`R8`: `R` *(Not specified)*; `C1`: `C` *(Not specified)*; `D1`–`D8`: `LED` *(Not specified)* |
| **Board Outline (`PCB.kicad_pcb`)** | `136.50 × 103.50 mm` |
| **Copper Stackup** | 2 signal layers (`F.Cu`, `B.Cu`), `1.6 mm` FR4 core (`0.035 mm` Cu/layer) |
| **Track Summary** | `133` segments on `F.Cu` (`921.28 mm`, `0.2 mm` wide), `1` stub on `B.Cu` (`0.1131 mm`), `0` vias, `0` copper zones |
| **Drills** | `66` PTH holes, `2` NPTH alignment holes (`J4`, `J5`), `0` corner mounting holes |

## 4. Validation & Manufacturing Status
- **Design Status:** Designed only
- **ERC / DRC Verification:** Not verified (no saved reports)
- **Manufacturing Status:** Not manufactured
- **Physical Testing:** Not performed

## 5. Technical Observations for Future Engineering Review
The following issues exist in the preserved November 2026 design files and should be addressed before manufacturing:
1. `#PWR04` (`power:GND`) is attached to the intended `+5V` bus, merging `U1.16 (VCC)`, `C1.1`, `J3.1`, and `D1`–`D8` anodes into `GND`.
2. `J4` (pins 1–4) and `J5` (pins 1–4) are wired to the vertical power/`GND` bus instead of decoder outputs `O0`–`O3`.
3. `U1.15` (`2E`) and `J1.3` are tied to the merged `#PWR04` net, and schematic text labels near `J1`, `J2`, and `J3` do not match the wired IC pins.
4. Exact values for `R1`–`R8`, `C1`, and `D1`–`D8` are not specified in the schematic, PCB, or BOM.
5. Archived Gerber exports under [`../../fabrication/legacy-unverified-exports/`](../../fabrication/legacy-unverified-exports/) have a `185.05 × 122.55 mm` outline and do not match the latest `136.50 × 103.50 mm` board in `PCB.kicad_pcb`.

## 6. Challenges & Planned Next Steps
- **Challenges Faced:** Learning KiCad, understanding IC pin connections, and designing the PCB layout.
- **Next Steps:** Complete datasheet pin review, fix schematic net errors, populate component values, run ERC/DRC, re-export verified Gerbers, fabricate, and document bench test results.
