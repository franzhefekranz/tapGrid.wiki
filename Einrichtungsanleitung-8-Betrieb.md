## 8. Betrieb

### 8.1 Automatische Datensicherung

Nur auf dem Server. Zusätzlich zum Backup-Knopf in der Weboberfläche (und zur Spiegelung, falls eingerichtet) sichert der Dienst `tapgrid-sicherung.timer` die Datenbank jede Nacht um 02:15 nach `/var/lib/tapgrid/sicherung` und hebt 30 Tage auf.

```bash
sudo ls -l /var/lib/tapgrid/sicherung          # vorhandene Sicherungen
sudo systemctl start tapgrid-sicherung         # sofort sichern
systemctl list-timers tapgrid-sicherung        # nächster Termin
```

Diese Sicherung liegt auf demselben Datenträger wie die Daten. Mindestens einmal pro Woche eine Kopie außerhalb des Pi ablegen (Backup-Knopf, NAS oder USB-Stick). Zurückspielen: `sudo systemctl stop tapgrid-web`, die gewünschte Datei als `/var/lib/tapgrid/tapgrid.db` kopieren, `sudo chown tapgrid:tapgrid /var/lib/tapgrid/tapgrid.db`, `sudo systemctl start tapgrid-web`.

### 8.2 Updates

Einmal im Monat außerhalb der Arbeitszeit:

```bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```

Neue Versionen von tapGrid: die neuen Pakete herunterladen (5.1) und genauso installieren. `config.ini`, Datenbank und Zertifikate bleiben erhalten, die Dienste starten selbst neu. Auf Clients mit Schreibschutz vorher das Overlay ausschalten (7.7).

### 8.3 Zugriff absichern

Weboberfläche und Terminals sind per HTTPS verschlüsselt (5.5), die Clients prüfen das Zertifikat des Servers gegen die eigene CA. Den Port 443 trotzdem nie im Router ins Internet freigeben; für Zugriff von außen ein VPN verwenden (z. B. FRITZ!Box-VPN oder WireGuard). Ein verlorenes oder gestohlenes Terminal unter **Terminals** sofort sperren.

SSH-Zugang schützen: sicheres Passwort für den eigenen Benutzer, und wenn möglich Anmeldung per Schlüssel statt Passwort.

### 8.4 Ins Gehäuse einbauen

![Bild 3: Zuschnitt des Gehäuses (rot schneiden, blau gravieren, Logo in seinen Grautönen)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_gehaeuse_zuschnitt.png)

1. Displayrahmen hinter die Front leimen, sodass die sichtbare Fläche des Displays mittig im Fenster sitzt; Display einlegen.
2. RFID-Rahmen hinter das gravierte Kartensymbol leimen. RC522 mit der glatten Rückseite (ohne Bauteile) nach vorne an die Front legen, die Stiftleiste nach rechts zu den Funkwellen; so liegt die Antenne hinter dem Kartensymbol. Abgewinkelte Stiftleiste auf der Bauteilseite einlöten, damit keine Pins nach vorne stehen. Mit Heißkleber oder Klebepad fixieren. Lage und Maße: Bild 3b und Tabelle unten.
3. LEDs von innen in die Löcher der Front drücken (grün links bei „OK“, rot rechts bei „FEHLER“).
4. Seiten, Deckel und Boden einstecken; Deckel und Boden haben die Lüftungslöcher.
5. Netzteil- und ggf. Netzwerkkabel von unten durch die Öffnung im Boden führen (die Stecker passen durch) und anschließen. Die Kabelblende von außen darüberschieben: USB-Kabel in den schmalen, Netzwerkkabel in den breiten Schlitz. Blende mit zwei M3-Schrauben (10 mm) und Muttern innen festschrauben; danach bleibt nur Platz für die Kabel.
6. Rückwand über die Langlöcher an die Abstandsbolzen schrauben und aufstecken.
7. Zwei Schrauben im Abstand von 80 mm waagerecht in die Wand setzen (Kopf ca. 3 mm vorstehen lassen), Gehäuse mit den Schlüssellöchern einhängen und nach unten ziehen.

Montagehöhe: Kartensymbol etwa 110–130 cm über dem Boden, nicht in direkter Sonne und nicht über einem Heizkörper.

**Lage des RC522** (Maße in mm ab Außenkante der Front, Blick von vorne; gilt für Lasergehäuse und 3D-Druck):

![Bild 3b: Lage des RC522 in der Front](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_rc522_masse.png)

| Gehäuse | Front außen | Platine ab oben | ab unten | ab links/rechts | Mitte (von links / von oben) | RFID-Rahmen 70,5 × 50: ab oben / links |
| --- | --- | --- | --- | --- | --- | --- |
| Touch (DSI), 2 mm und 3D-Druck | 128 × 150 | 89,2 | 21,2 | 34 | 64 / 109 | 84 / 28,8 |
| LCD, ESP32, ESP32-C3, 2 mm und 3D-Druck | 110 × 135 | 60,2 | 35,2 | 25 | 55 / 80 | 55 / 19,8 |
| Touch (DSI), 3 mm | 130 × 152 | 90,2 | 22,2 | 35 | 65 / 110 | 85 / 29,8 |
| LCD, ESP32, ESP32-C3, 3 mm | 112 × 137 | 61,2 | 36,2 | 26 | 56 / 81 | 56 / 20,8 |
| Farbdisplay (Pi, ESP32, C3), 2 mm und 3D-Druck | 110 × 150 | 75,2 | 35,2 | 25 | 55 / 95 | 70 / 19,8 |
| Farbdisplay (Pi, ESP32, C3), 3 mm | 112 × 152 | 76,2 | 36,2 | 26 | 56 / 96 | 71 / 20,8 |

Die Platine (60 × 39,5 mm) sitzt waagerecht und mittig, die Stiftleiste rechts (von vorne gesehen). Die Antennenspule liegt dann links hinter dem gravierten Kartensymbol. Die Rückseite der Front hat eine leichte Gravur als Anschlag für den RFID-Rahmen. Bei einem eigenen Gehäuse: Abstand zwischen Antenne und Außenseite höchstens etwa 5 mm Holz oder Kunststoff, kein Metall davor oder direkt dahinter; mindestens 10 mm Abstand zu Display, Pi und Kabeln. Maße für alle Varianten ausgeben: `python3 gehaeuse/rc522_masse.py --tabelle`.

**LCD-Variante** (`gehaeuse_tapgrid_lcd.svg`): Das LCD-Modul von innen mit vier M3-Schrauben an die Front schrauben, sodass der schwarze Rahmen im Ausschnitt sitzt. Der Pi sitzt quer mit Abstandsbolzen auf der Rückwand (Langlöcher): Bauteilseite nach vorne, GPIO-Leiste oben, USB-C-Buchse unten zur Kabelöffnung, USB- und Netzwerkbuchsen von vorne gesehen rechts. Die Langlöcher sind so versetzt, dass die Platine dann mittig im Gehäuse sitzt. RFID-Rahmen und LEDs wie oben.

**Farbdisplay ST7789** (`gehaeuse_tapgrid_tft.svg` mit Pi, `gehaeuse_tapgrid_esp32_tft.svg`, `gehaeuse_tapgrid_c3_tft.svg`): wie die LCD- bzw. ESP32-Gehäuse, aber 15 mm höher (110 × 150 mm). Die Front hat ein Fenster für die sichtbare Fläche (29 × 33,6 mm, Ecken gerundet).

![Bild 3c: Zuschnitt mit Farbdisplay ST7789 (110 × 150 × 44 mm)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_gehaeuse_tft.png)

1. Den Displayrahmen innen so hinter die Front leimen, dass seine Öffnung mittig um das Fenster liegt (die leichte Gravur auf der Innenseite zeigt die Lage). Die Displayplatine (31,4 × 48,6 mm) sitzt senkrecht, die Anschlussleiste unten; die Platine beginnt 9 mm unter der Oberkante (Bild 3b).
2. Das Display mit dem Glas nach vorne in den Rahmen legen: Das Glas (30,5 × 37,6 mm, Eckradius 5 mm) liegt im Rahmen an der Front an, die Platine liegt hinten auf dem Rahmen auf. Vier Schrauben M2 × 8 mm von vorne durch Front, Rahmen und die Löcher der Platine stecken (Mittenabstand 24,1 × 44 mm) und hinten mit Muttern M2 handfest anziehen – nicht zu fest, sonst biegt sich die Platine und drückt auf das Glas. Beim 3D-Druckgehäuse liegt die Platine statt auf dem Rahmen auf vier angedruckten Pfosten.
3. Die Schutzfolie vorher abziehen. Zeigt das Bild auf dem Kopf, in der `config.ini` `drehung = 180` setzen (ESP32: `TFT_DREHUNG 2` in `config.h`).
4. Vor dem Lasern die Maße am eigenen Display nachmessen: Sie stehen als `TFT_GLAS_W/H/R` (Glas), `TFT_AKTIV_W/H` (sichtbare Fläche) und `TFT_LOCH_X/Y` (Lochabstand der Platine) in `gehaeuse/gehaeuse.py`. Sitzt das Glas nicht mittig auf der Platine, den Versatz in `TFT_GLAS_DY` eintragen und die Dateien neu erzeugen (`python3 gehaeuse.py --variante tft`).

**3 mm Sperrholz statt 2 mm:** die Dateien mit der Endung `_3mm` nehmen (z. B. `gehaeuse_tapgrid_lcd_3mm.svg`, erzeugt mit `python3 gehaeuse.py --variante lcd --material 3`). Die Innenmaße bleiben gleich, das Gehäuse wird außen in jeder Richtung 2 mm größer; Zinken, Ausschnitte und Gravur passen sich an. Der RC522 liest durch 3 mm Holz genauso zuverlässig; er muss nur direkt an der Innenseite der Front anliegen. Die Schrauben des LCD-Moduls brauchen 1 mm mehr Länge.

**3D-Druck statt Laser** (`gehaeuse/3d/`): Das Gehäuse ist aus einem Stück, der Deckel (Rückwand) schnappt mit vier Rastzungen ein. Maße, Ausschnitte und Gravur sind dieselben wie beim Lasergehäuse; Display- und RFID-Rahmen sind innen an die Front angedruckt.

![Bild 3a: 3D-Druck-Gehäuse (LCD-Variante), Deckel mit Rastzungen](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_gehaeuse_3d.png)

- **Dateien:** `stl/tapgrid3d_<variante>_gehaeuse_de.stl` (englische Gravur: `_en`) und `stl/tapgrid3d_<variante>_deckel.stl`, Varianten `dsi`, `lcd`, `esp32`, `c3` sowie `tft`, `esp32_tft` und `c3_tft` mit Farbdisplay. Zum Anpassen die OpenSCAD-Dateien `tapgrid3d_<variante>_<sprache>.scad`.
- **Drucken:** Gehäuse mit der Front nach unten, Deckel mit der Außenseite nach unten, beides ohne Stützen. PETG ist am besten, weil die Rastzungen darin dauerhaft federn; PLA geht auch. 0,2 mm Schichthöhe, 3 Wandlinien.
- **Farbige Schrift:** Die Gravur ist 0,6 mm tief. Mit der Farbe der Front beginnen, nach 0,6 mm (bei 0,2 mm Schichthöhe nach der 3. Schicht) auf die Schriftfarbe wechseln und zwei Schichten später zurück.
- **Zusammenbau:** Display bzw. LCD, RC522 und LEDs wie oben einsetzen; den RC522 im angedruckten Rahmen mit Heißkleber fixieren. Pi bzw. ESP32 sitzen auf dem Deckel. Kabel von unten durch die Öffnung im Boden führen und die Kabelblende (`stl/tapgrid3d_kabelblende.stl`) mit zwei M3-Schrauben und Muttern festschrauben, dann den Deckel aufsetzen und eindrücken, bis alle vier Nasen hörbar in den Fenstern der Seitenwände einrasten.
- **Öffnen:** die vier Nasen nacheinander mit einem kleinen Schraubendreher durch die Fenster nach innen drücken und den Deckel abziehen.
- **Ändern:** nach Änderungen an `gehaeuse/gehaeuse.py` die Dateien mit `python3 gehaeuse/gehaeuse3d.py` neu erzeugen; STL und Vorschaubilder rendert der Workflow „3D-Gehäuse rendern“ nach dem Push.

### 8.5 Abnahme-Checkliste

- [ ] Pi startet nach Stromunterbrechung ohne Eingriff, Terminal erscheint im Vollbild
- [ ] Display geht auch nach 15 Minuten ohne Berührung nicht aus
- [ ] Uhrzeit am Terminal stimmt (`timedatectl`: synchronized yes)
- [ ] Karte durch das Holz lesbar: grün „KOMMEN“, zweites Vorhalten nach 60 s blau „GEHEN“
- [ ] LEDs und Summer reagieren
- [ ] Unbekannte Karte erscheint unter **Karten** in der Weboberfläche
- [ ] Weboberfläche von einem Büro-PC erreichbar, Anmeldung als Admin klappt
- [ ] Firma, Bundesland, Sprache und Feiertage eingestellt, alle Mitarbeiter angelegt und Karten zugeordnet
- [ ] Zweites Admin-Konto angelegt
- [ ] Nächtliches Backup läuft (am Folgetag Datei in `/var/lib/tapgrid/sicherung` prüfen), erste Kopie außerhalb des Pi abgelegt
- [ ] Testbuchungen gelöscht bzw. Testmitarbeiter deaktiviert

Zusätzlich bei Server und Clients:

- [ ] Server läuft von der SSD (`findmnt /` zeigt `/dev/sda2`)
- [ ] `sudo hwclock -r` liefert die richtige Zeit; nach Neustart ohne Netzwerkkabel stimmt die Uhr
- [ ] Weboberfläche nur noch per `https://` erreichbar, `http://` leitet um; kein Zertifikatsfehler auf den Büro-PCs
- [ ] Jeder Client erscheint unter **Terminals** als online
- [ ] Netzwerkkabel am Client ziehen, Karte vorhalten: orange „GESPEICHERT“; Kabel wieder stecken: Buchung erscheint innerhalb von 30 s in der Weboberfläche
- [ ] Clients: `findmnt /` zeigt `overlay`, `sudo tapgrid-puffer-einrichten status` zeigt `TGPUFFER eingehängt`
- [ ] Netzwerkkabel am Client ziehen, Karte vorhalten, Client vom Strom trennen und wieder starten, Kabel stecken: Buchung kommt trotzdem an
- [ ] Spiegelung (falls eingerichtet): Einstellungen zeigen „Synchron“, neue Buchung ist in der externen Datenbank sichtbar
