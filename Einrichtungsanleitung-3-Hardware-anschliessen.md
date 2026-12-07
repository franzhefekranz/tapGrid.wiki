## 3. Hardware anschließen

Alles nur im ausgeschalteten Zustand verdrahten. Die Pin-Nummern sind die physischen Nummern der 40-poligen Leiste: Pin 1 (3V3) ist die Ecke neben dem SD-Kartenschlitz, ungerade Pins innen, gerade Pins am Platinenrand.

![Bild 1: Schaltplan mit Pinbelegung (aus `schaltplan/schaltplan_uebersicht.png`, als Fritzing-Datei `tapgrid.fzz`)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_schaltplan.png)

Denselben Schaltplan gibt es als KiCad-Projekt und PDF, siehe Kapitel 13.

### 3.1 Display

1. Flachbandkabel in den DSI-Anschluss des Pi stecken: Verriegelung hochziehen, Kabel bis zum Anschlag einschieben (Kontakte zur Platine), Verriegelung herunterdrücken. Beim Pi 5 den Anschluss DSI1 verwenden und das mitgelieferte 22-polige Kabel.
2. Pi mit M2,5-Abstandsbolzen auf die Rückseite des Displays schrauben.
3. Stromversorgung: Laut Waveshare-Wiki wird das 4.3inch DSI LCD über die DSI-Schnittstelle versorgt (ca. 1,2 W). Hat deine Display-Revision zusätzlich 5V/GND-Pins oder Pogo-Pins, diese an Pin 2 (5 V) und Pin 6 (GND) anschließen; sonst entfallen diese beiden Leitungen im Schaltplan.

### 3.2 RFID-Leser RC522

| RC522 | Pi-Pin | Funktion |
| --- | --- | --- |
| 3.3V | 17 | Versorgung – **niemals an 5 V** |
| RST | 22 | GPIO25 |
| GND | 20 | Masse |
| IRQ | – | nicht anschließen |
| MISO | 21 | GPIO9 (SPI MISO) |
| MOSI | 19 | GPIO10 (SPI MOSI) |
| SCK | 23 | GPIO11 (SPI SCLK) |
| SDA | 24 | GPIO8 (SPI CE0) |

Die Stiftleiste des RC522 nach hinten zeigen lassen (weg von der Front), damit die Antenne flach hinter dem Holz liegt.

### 3.3 LEDs und Summer

| Bauteil | Verdrahtung |
| --- | --- |
| LED grün | Pin 16 (GPIO23) → 330 Ω → Anode (langes Bein); Kathode (kurzes Bein, abgeflachte Seite) → Pin 25 (GND) |
| LED rot | Pin 18 (GPIO24) → 330 Ω → Anode; Kathode → Pin 30 (GND) |
| Summer | Pin 12 (GPIO18) → 1 kΩ → Basis BC547; Emitter → Pin 14 (GND); Kollektor → Summer −; Summer + → Pin 4 (5 V) |

BC547 von vorne (flache Seite mit Schrift zu dir, Beine nach unten): links Kollektor, Mitte Basis, rechts Emitter. Bei einem magnetischen Summer (mit Spule) zusätzlich eine Diode 1N4148 antiparallel zum Summer löten (Ring zur 5-V-Seite); Piezo-Summer brauchen keine.

Hinweis: Waveshare nutzt GPIO18 nur dann für die Helligkeitssteuerung per PWM, wenn das Display dafür umgebaut wurde. Wer das macht, legt den Summer auf einen anderen freien GPIO und ändert `summer_gpio` in der `config.ini`.

### 3.4 Optional: LCD 1602 (I²C)

Das zweizeilige Display hängt über den I²C-Adapter an vier Leitungen. Es ersetzt bei LCD-Clients das Touch-Display, kann aber auch zusätzlich betrieben werden.

| LCD-Adapter | Pi-Pin | Funktion |
| --- | --- | --- |
| GND | 39 | Masse |
| VCC | 4 | 5 V (teilt sich den Pin mit dem Summer) |
| SDA | 3 | GPIO2 (I²C SDA) |
| SCL | 5 | GPIO3 (I²C SCL) |

Der Adapter zieht SDA und SCL mit Widerständen auf 5 V; die Pins des Pi vertragen eigentlich nur 3,3 V. In der Praxis funktioniert das meist; wer sicher gehen will, entfernt die beiden Pull-up-Widerstände auf dem Adapter oder setzt einen Pegelwandler dazwischen. Den Kontrast stellt das blaue Potentiometer auf dem Adapter ein: ohne Einstellung zeigt das Display oft nur leere oder volle Kästchen.

**Farbdisplay ST7789 statt LCD 1602:** Kleine Farbdisplays mit Controller ST7789 und SPI-Anschluss (z. B. 1,69", 240 × 280 Pixel, ohne Touch) zeigen statt zweier Textzeilen eine große Uhr und bei jeder Buchung einen farbigen Bildschirm: grün Kommen, blau Gehen, gelb Hinweis, orange „gespeichert“ (Server nicht erreichbar), rot Fehler. Das Display teilt sich den SPI-Bus mit dem RC522 und nimmt die zweite Chip-Select-Leitung.

![Bild 1d: Farbdisplay ST7789 – Ruhe, Kommen, Gehen, Schon gebucht, Karte unbekannt, offline gespeichert](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_st7789.png)

| Display | Pi-Pin | Funktion |
| --- | --- | --- |
| VCC | 1 | 3,3 V (nicht 5 V) |
| GND | 6 | Masse |
| SCL | 23 | GPIO11 (SPI SCLK, gemeinsam mit RC522) |
| SDA | 19 | GPIO10 (SPI MOSI, gemeinsam mit RC522) |
| CS | 26 | GPIO7 (SPI CE1; der RC522 hängt an CE0) |
| DC | 13 | GPIO27 |
| RES | 15 | GPIO22 |
| BLK | 33 | GPIO13 (Hintergrundlicht; oder fest an 3,3 V) |

In der `config.ini` `anzeige = st7789` setzen, am einfachsten mit `sudo tapgrid-rolle server-tft` bzw. `client-tft` (5.2). Andere Pins, Größe oder Lage des Panels stehen unter `[hardware]` (`tft_dc_gpio`, `tft_rst_gpio`, `tft_bl_gpio`, `tft_breite`, `tft_hoehe`, `tft_x_versatz`, `tft_y_versatz`); `drehung = 90` legt das Display quer. Ist das Bild um einige Pixel verschoben oder am Rand verrauscht, stimmt der Versatz nicht: 1,69" mit 240 × 280 braucht `tft_y_versatz = 20`, 1,3"/1,54" mit 240 × 240 meist `0`. Passende Gehäuse (Pi, ESP32, ESP32-C3) beschreibt 8.4.

### 3.5 Server: Echtzeituhr DS3231

| DS3231 | Pi-Pin | Funktion |
| --- | --- | --- |
| VCC | 1 | 3,3 V (nicht 5 V) |
| GND | 9 | Masse |
| SDA | 3 | GPIO2 (I²C SDA) |
| SCL | 5 | GPIO3 (I²C SCL) |

Die verbreiteten Module ZS-042 haben eine Ladeschaltung für einen Akku (LIR2032). Mit einer normalen Batterie CR2032 die Ladeschaltung abklemmen (Diode oder 200-Ω-Widerstand neben dem Batteriehalter auslöten), sonst kann die Batterie auslaufen. LCD und DS3231 können gleichzeitig am selben I²C-Bus hängen (Adressen 0x27/0x3F und 0x68).

**Alternative DS1307** (z. B. Modul „Tiny RTC“): geht ebenfalls, mit drei Unterschieden. Der DS1307 braucht 5 V an VCC (Pin 2 oder 4 statt Pin 1). Die Pull-up-Widerstände des Moduls ziehen SDA und SCL auf 5 V; sie müssen entfernt werden (auf dem Tiny RTC R2 und R3), die Pull-ups des Pi genügen. Der DS1307 geht ohne Netz um etwa 1–2 Minuten im Monat falsch, der DS3231 um etwa 1 Minute im Jahr; solange der Server Internetzeit hat, gleicht chrony das laufend aus. Auch der Tiny RTC hat eine Ladeschaltung für LIR2032: Mit einer CR2032 die Diode D1 entfernen. In Abschnitt 4.6 dann `dtoverlay=i2c-rtc,ds1307` statt `ds3231` eintragen.

![Bild 1a: Gehäuse-Zuschnitt der LCD-Variante (110 × 135 × 44 mm), Pi auf der Rückwand](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_gehaeuse_lcd.png)

### 3.6 Vor dem ersten Einschalten prüfen

- [ ] RC522 an 3,3 V (Pin 17), nicht an 5 V
- [ ] Kein Kabel verrutscht (häufigster Fehler: eine Reihe versetzt)
- [ ] LEDs richtig herum
- [ ] DSI-Kabel richtig herum und verriegelt
