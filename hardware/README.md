# Hardware

This directory contains the editable EasyEDA Pro source for POZS MOBO, the exported schematic PDF, and room for the remaining fabrication deliverables.

> [!CAUTION]
> **Abandoned / unmaintained project.** POZS MOBO is no longer developed, tested, or supported. The design may be wrong, unfinished, or inconsistent, and the schematic and PCB may contain mistakes or unclear sections. Treat everything here as unverified reference material and review it independently before use or fabrication.

## Source

| File | Description |
| --- | --- |
| [`easyeda/pozs_mobo.epro2`](easyeda/pozs_mobo.epro2) | EasyEDA Pro project archive created with EasyEDA Pro 4.1.140 |
| [`exports/schematic/pozs_mobo-schematic.pdf`](exports/schematic/pozs_mobo-schematic.pdf) | Exported schematic PDF (1 page) |

The archive includes:

- Schematic `Schematic1_1` (`P1`, sheet `mobo only`)
- PCB `PCB1_1`, including the main controller board and two motor-breakout boards
- Preview images embedded by EasyEDA

The archive is the EasyEDA export with account and client metadata sanitized: profile fields are blank, identifiers are anonymous, and the design data itself is unchanged. Its SHA-256 checksum is:

```text
cf4dddb80b23070538072cd7eb50dd1963c2ede6a8d1654b9eb3e1abdeac1b97
```

### Opening the source

1. Install EasyEDA Pro **4.1.140 or newer**.
2. Open or import `easyeda/pozs_mobo.epro2`.
3. Review both the schematic and PCB before making any changes or placing orders. They may contain errors or unclear sections.

## Exports

The schematic PDF is included. The remaining files have **not** been exported; they may never be added because the project is unmaintained.

| Export | Path | Status |
| --- | --- | --- |
| Schematic PDF | `exports/schematic/pozs_mobo-schematic.pdf` | ✅ Included |
| Gerber files (`.zip`) | `exports/gerber/pozs_mobo-gerber.zip` | ❌ Not included |
| Drill files | `exports/gerber/` or inside the Gerber archive | ❌ Not included |
| BOM (CSV) | `exports/bom/pozs_mobo-bom.csv` | ❌ Not included |
| Pick-and-place / CPL (CSV) | `exports/assembly/pozs_mobo-cpl.csv` | ❌ Not included |

### Export checklist

- [x] Export the schematic as PDF.
- [ ] Run a design rule check (DRC) in EasyEDA Pro and review any remaining warnings.
- [ ] Confirm the PCB stack-up, board outlines, and breakaway/panelization approach for the main board and the two motor-breakout boards.
- [ ] Export Gerber and drill files.
- [ ] Export the BOM and verify part values, footprints, and LCSC part numbers.
- [ ] Export the pick-and-place / CPL file and check rotations and sides.
- [ ] Review the exported files in an independent Gerber viewer before fabrication.

## Notes

- **Firmware is not included in this repository.**
- The `v0.01` prototype has not been production-validated. Treat all files as prototype material and check them independently.
- If you fork and continue development, keep changes to `easyeda/pozs_mobo.epro2` and the exports in the same commit so they stay in sync.
- Hardware files and their derivatives are licensed under **CC BY-NC-SA 4.0**; see the repository [`LICENSE`](../LICENSE).
