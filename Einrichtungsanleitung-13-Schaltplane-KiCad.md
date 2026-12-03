## 13. Schaltpläne (KiCad)

Alle Schaltungen gibt es zusätzlich als KiCad-Projekt (KiCad 8 oder 9) im Ordner `schaltplan/kicad/`, mit eigener Bauteilbibliothek `tapgrid.kicad_sym`. Verbunden wird über Netzlabels: gleiche Namen sind miteinander verbunden. Die Pinbelegung ist dieselbe wie in Kapitel 3 und 12; die elektrische Regelprüfung (ERC) meldet keine Fehler.

- **Ansehen und drucken:** `schaltplan/kicad/export/tapGrid_Schaltplaene_de.pdf` enthält alle drei Pläne (englisch: `tapGrid_schematics_en.pdf`), dazu je Plan eine SVG-Datei.
- **Bearbeiten:** `tapgrid_pi.kicad_pro`, `tapgrid_esp32.kicad_pro` oder `tapgrid_esp32c3.kicad_pro` in KiCad öffnen.
- **Neu erzeugen:** Die Pläne entstehen aus `python3 schaltplan/kicad/kicad_erzeugen.py`; nach dem Push prüft der Workflow „KiCad-Schaltpläne“ sie mit KiCad und exportiert PDF und SVG neu.

![Bild 5: Raspberry Pi (Terminal oder Server) mit RC522, LEDs, Summer, LCD 1602 und DS3231](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_kicad_pi.png)

![Bild 6: ESP32-Terminal mit Pegelwandler und LCD 1602](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_kicad_esp32.png)

![Bild 7: Terminal mit ESP32-C3 Super Mini](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_kicad_esp32c3.png)
