## 13. Schaltpläne (KiCad)

Alle Schaltungen gibt es zusätzlich als KiCad-Projekt (KiCad 8 oder 9) im Ordner `schaltplan/kicad/`, mit eigener Bauteilbibliothek `tapgrid.kicad_sym`. Verbunden wird über Netzlabels: gleiche Namen sind miteinander verbunden. Die Pinbelegung ist dieselbe wie in Kapitel 3 und 12; die elektrische Regelprüfung (ERC) meldet keine Fehler.

- **Ansehen und drucken:** `schaltplan/kicad/export/tapGrid_Schaltplaene_de.pdf` enthält alle Pläne (englisch: `tapGrid_schematics_en.pdf`), dazu je Plan eine SVG-Datei.
- **Farbdisplay ST7789:** Dieselben drei Pläne mit Farbdisplay statt LCD 1602 heißen `tapgrid_pi_st7789`, `tapgrid_esp32_st7789` und `tapgrid_esp32c3_st7789`. Am ESP32 entfällt der Pegelwandler, weil Display und RC522 beide mit 3,3 V arbeiten.
- **Bearbeiten:** die passende `.kicad_pro`-Datei (z. B. `tapgrid_pi.kicad_pro`) in KiCad öffnen.
- **Neu erzeugen:** Die Pläne entstehen aus `python3 schaltplan/kicad/kicad_erzeugen.py`; nach dem Push prüft der Workflow „KiCad-Schaltpläne“ sie mit KiCad und exportiert PDF und SVG neu.

![Bild 5: Raspberry Pi (Terminal oder Server) mit RC522, LEDs, Summer, LCD 1602 und DS3231](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_kicad_pi.png)

![Bild 6: ESP32-Terminal mit Pegelwandler und LCD 1602](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_kicad_esp32.png)

![Bild 7: Terminal mit ESP32-C3 Super Mini](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_kicad_esp32c3.png)

![Bild 7a: Raspberry Pi mit Farbdisplay ST7789 (Display an SPI0 CE1, RC522 an CE0)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_kicad_pi_st7789.png)

![Bild 7b: ESP32-Terminal mit Farbdisplay ST7789, ohne Pegelwandler](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_kicad_esp32_st7789.png)

![Bild 7c: ESP32-C3 Super Mini mit Farbdisplay ST7789](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_kicad_esp32c3_st7789.png)
