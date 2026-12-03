## 13. Schematics (KiCad)

All circuits are also available as a KiCad project (KiCad 8 or 9) in the folder `schaltplan/kicad/`, with its own part library `tapgrid.kicad_sym`. Connections are made via net labels: identical names are connected. The pin assignment is the same as in chapters 3 and 12; the electrical rules check (ERC) reports no errors.

- **View and print:** `schaltplan/kicad/export/tapGrid_schematics_en.pdf` contains all three schematics (German: `tapGrid_Schaltplaene_de.pdf`), plus an SVG file per schematic.
- **Edit:** open `tapgrid_pi_en.kicad_pro`, `tapgrid_esp32_en.kicad_pro` or `tapgrid_esp32c3_en.kicad_pro` in KiCad (German versions without `_en`).
- **Regenerate:** the schematics are created by `python3 schaltplan/kicad/kicad_erzeugen.py`; after the push, the workflow “KiCad-Schaltpläne” checks them with KiCad and exports PDF and SVG again.

![Figure 5: Raspberry Pi (terminal or server) with RC522, LEDs, buzzer, LCD 1602 and DS3231](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_kicad_pi.png)

![Figure 6: ESP32 terminal with level shifter and LCD 1602](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_kicad_esp32.png)

![Figure 7: terminal with ESP32-C3 Super Mini](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_kicad_esp32c3.png)
