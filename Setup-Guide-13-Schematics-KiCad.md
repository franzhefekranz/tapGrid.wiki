## 13. Schematics (KiCad)

All circuits are also available as a KiCad project (KiCad 8 or 9) in the folder `schaltplan/kicad/`, with its own part library `tapgrid.kicad_sym`. Connections are made via net labels: identical names are connected. The pin assignment is the same as in chapters 3 and 12; the electrical rules check (ERC) reports no errors.

- **View and print:** `schaltplan/kicad/export/tapGrid_schematics_en.pdf` contains all schematics (German: `tapGrid_Schaltplaene_de.pdf`), plus an SVG file per schematic.
- **ST7789 colour display:** The same three schematics with a colour display instead of the LCD 1602 are called `tapgrid_pi_st7789`, `tapgrid_esp32_st7789` and `tapgrid_esp32c3_st7789`. On the ESP32 the level shifter is not needed because display and RC522 both run on 3.3 V.
- **Edit:** open the matching `.kicad_pro` file (e.g. `tapgrid_pi.kicad_pro`) in KiCad.
- **Regenerate:** the schematics are created by `python3 schaltplan/kicad/kicad_erzeugen.py`; after the push, the workflow “KiCad-Schaltpläne” checks them with KiCad and exports PDF and SVG again.

![Figure 5: Raspberry Pi (terminal or server) with RC522, LEDs, buzzer, LCD 1602 and DS3231](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_kicad_pi.png)

![Figure 6: ESP32 terminal with level shifter and LCD 1602](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_kicad_esp32.png)

![Figure 7: terminal with ESP32-C3 Super Mini](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_kicad_esp32c3.png)

![Figure 7a: Raspberry Pi with ST7789 colour display (display on SPI0 CE1, RC522 on CE0)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_kicad_pi_st7789.png)

![Figure 7b: ESP32 terminal with ST7789 colour display, no level shifter](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_kicad_esp32_st7789.png)

![Figure 7c: ESP32-C3 Super Mini with ST7789 colour display](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_kicad_esp32c3_st7789.png)
