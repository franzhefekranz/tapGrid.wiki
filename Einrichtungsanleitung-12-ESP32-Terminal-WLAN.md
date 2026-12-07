## 12. ESP32-Terminal (WLAN)

Statt eines Raspberry Pi kann auch ein ESP32 als Client-Terminal dienen. Er bucht wie die Pi-Clients per HTTPS mit eigenem Token beim Server, zeigt die Meldungen auf einem LCD 1602 und gibt dieselben Signale über LEDs und Summer. Vorteile: Bauteile für etwa 15 €, kein Betriebssystem und keine SD-Karte, Start in wenigen Sekunden, und gepufferte Buchungen überstehen im Flash-Speicher auch einen Stromausfall. Ein Touch-Display gibt es in dieser Variante nicht.

| Teil | Hinweis |
| --- | --- |
| ESP32 DevKit (ESP32-WROOM-32, 30 oder 38 Pins) | mit USB-Anschluss; „ESP32 Dev Module“ in der Arduino IDE; kleiner und günstiger: ESP32-C3 Super Mini (12.7) |
| RC522 RFID-Modul 13,56 MHz | wie beim Pi |
| LCD 1602 mit I²C-Adapter (PCF8574) | Adresse 0x27 oder 0x3F |
| Pegelwandler I²C (BSS138, 2 Kanäle) | oder die Pull-up-Widerstände auf dem LCD-Adapter entfernen |
| LED grün und rot, 2× 330 Ω, BC547, 1 kΩ, Summer 5 V | wie beim Pi |
| USB-Netzteil 5 V / 1 A und USB-Kabel | Micro-USB oder USB-C, je nach Board |
| Gehäuse `gehaeuse_tapgrid_esp32.svg` | 110 × 135 × 38 mm, 2 mm Sperrholz |

### 12.1 Verdrahtung

![Bild 4: Schaltplan des ESP32-Terminals](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_esp32_schaltplan.png)

Der ESP32 arbeitet mit 3,3 V. Der RC522 hängt deshalb an 3V3. Das LCD braucht 5 V (Pin VIN bzw. 5V, kommt vom USB-Anschluss), seine I²C-Leitungen ziehen die Widerstände auf dem Adapter aber auf 5 V hoch. Dazwischen gehört ein Pegelwandler, oder die beiden Pull-up-Widerstände auf dem Adapter werden entfernt; die internen Pull-ups des ESP32 genügen für die kurze Leitung. Die GPIO-Nummern stehen auf der Platine; die Lage der Pins unterscheidet sich zwischen 30- und 38-Pin-Boards.

**Farbdisplay ST7789 statt LCD 1602:** In `config.h` die Zeile `#define ANZEIGE_ST7789` aktivieren und in der Arduino IDE zusätzlich die Bibliotheken „Adafruit ST7735 and ST7789 Library“ und „Adafruit GFX Library“ installieren. Das Display hängt mit eigenem CS am SPI-Bus des RC522 und braucht weder Pegelwandler noch I²C. Es zeigt dieselben Bildschirme wie am Pi (Bild 1d); Umlaute werden umschrieben (ä → ae), weil die Schriften der Bibliothek nur ASCII kennen.

| Display | ESP32 DevKit | ESP32-C3 Super Mini |
| --- | --- | --- |
| VCC, GND | 3V3, GND | 3V3, GND |
| SCL, SDA | GPIO18, 23 (wie RC522 SCK, MOSI) | GPIO4, 6 (wie RC522 SCK, MOSI) |
| CS | GPIO13 | GPIO9 (statt LCD-SCL) |
| DC | GPIO4 | GPIO8 (statt LCD-SDA) |
| RES | GPIO16 | an 3V3 |
| BLK | GPIO17 | an 3V3 |

Größe und Lage stellen `TFT_BREITE`, `TFT_HOEHE` und `TFT_DREHUNG` in `config.h` ein.

### 12.2 Server vorbereiten

1. Das Server-Zertifikat muss die IP-Adresse des Servers enthalten (Abschnitt 5.5, zweiter Parameter von `zertifikat.sh`). Der ESP32 kann `.local`-Namen nicht auflösen; er verbindet sich über die feste IP-Adresse.
2. In der Weboberfläche unter **Terminals** ein neues Terminal anlegen (z. B. „ESP32 Werkstatt“) und das Token notieren.
3. Den Inhalt von `/etc/tapgrid/tls/ca.crt` anzeigen und kopieren: `cat /etc/tapgrid/tls/ca.crt`.

### 12.3 Firmware aufspielen

1. Arduino IDE 2 installieren, unter **Datei → Einstellungen → Zusätzliche Boardverwalter-URLs** `https://espressif.github.io/arduino-esp32/package_esp32_index.json` eintragen und im Boardverwalter **esp32** von Espressif installieren (Version 3.0 oder neuer).
2. Im Bibliotheksverwalter **MFRC522** und **LiquidCrystal I2C** (Frank de Brabander) installieren.
3. Den Ordner `client_esp32/tapgrid_esp32/` öffnen, `config.example.h` nach `config.h` kopieren und ausfüllen: WLAN, `SERVER_URL` mit der IP-Adresse, `NTP_SERVER`, Token, Name und den Inhalt von `ca.crt`.
4. Board **ESP32 Dev Module** und den USB-Port wählen, **Hochladen**.
5. Im seriellen Monitor (115200 Baud) erscheinen I²C-Adresse des LCD, Version des RC522, WLAN-Adresse und Uhrzeit. Ist die LCD-Adresse nicht 0x27, `LCD_ADRESSE` in `config.h` ändern und erneut hochladen.

Das Terminal zeigt danach Datum, Uhrzeit und „Karte vorhalten“; unter **Terminals** erscheint es als online. Die Sprache folgt der Standardsprache des Servers, außer `SPRACHE` in `config.h` ist gesetzt. Nach Änderungen an den LCD-Texten in `i18n/texte.csv` erzeugt `python3 tools/esp32_texte.py` die Datei `texte.h` neu; danach die Firmware neu hochladen.

### 12.4 Verhalten im Betrieb

| Situation | Anzeige |
| --- | --- |
| Ruhezustand | Wochentag, Datum, Uhrzeit; darunter die Begrüßung aus den Einstellungen oder „Karte vorhalten“ |
| Buchung | wie am LCD-Terminal mit Pi: Art, Uhrzeit, Name, danach Heute und Saldo |
| Server nicht erreichbar | „Gespeich.“ mit Uhrzeit; im Ruhezustand „Puffer: n“. Bis zu 300 Buchungen bleiben im Flash und werden alle 15 Sekunden nachgereicht, sobald der Server wieder antwortet |
| Kein WLAN | „! WLAN fehlt“; der ESP32 verbindet sich selbstständig neu |
| Keine Uhrzeit | „Uhrzeit fehlt“: Ohne Uhrzeit kann er nicht puffern; NTP-Server und Netz prüfen |

Den Ablauf der Firmware zeigt Bild 12a als Programmablaufplan: `setup()` läuft einmal nach dem Einschalten, `loop()` danach ununterbrochen, `karteGelesen()` bei jeder neuen Karte. Ausführlich kommentiert ist er in `client_esp32/tapgrid_esp32/tapgrid_esp32.ino`, Hintergründe stehen in `docs/ENTWICKLER.md`.

![Bild 12a: Programmablaufplan der ESP32-Firmware](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_esp32_ablauf.png)

### 12.5 Gehäuse

![Bild 5: Zuschnitt des ESP32-Gehäuses (110 × 135 × 38 mm)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_gehaeuse_esp32.png)

Die Front ist dieselbe wie bei der LCD-Variante. Auf die Innenseite der Rückwand werden die drei Halteleisten geleimt: mittig hinter dem RFID-Feld, das offene Ende nach unten. Das ESP32-Board dient beim Leimen als Lehre. Das Board liegt mit den Stiftleisten nach vorne zwischen den Leisten und wird mit einem Tropfen Heißkleber gesichert. Das USB-Kabel läuft nach unten durch die Kabelöffnung im Boden und die Kabelblende.

### 12.6 Fehlerbehebung

| Problem | Prüfen / Lösung |
| --- | --- |
| LCD bleibt leer oder zeigt Kästchen | Kontrastregler am Adapter, `LCD_ADRESSE`, Pegelwandler bzw. Pull-ups |
| „! Server offline“, serieller Monitor meldet einen SSL-Fehler | `ca.crt` vollständig eingefügt? IP-Adresse in `SERVER_URL` steht im Zertifikat? Uhrzeit vorhanden? |
| „Fehler HTTP 401“ | Token falsch oder Terminal gesperrt (Weboberfläche → **Terminals**) |
| Karte wird nicht gelesen | RC522 an 3V3, SPI-Leitungen nach Schaltplan; serieller Monitor zeigt die Version (0x00 oder 0xFF = Verdrahtung) |
| „Uhrzeit fehlt“ | `NTP_SERVER` muss erreichbar sein; chrony auf dem Server erlaubt das eigene Netz (4.6) |
| ESP32-C3 Super Mini findet das WLAN nicht oder verliert es | `WLAN_SENDELEISTUNG` in `config.h` (12.7); Stiftleiste an Pin 21 nicht bestücken; näher an den Access Point |

### 12.7 ESP32-C3 Super Mini statt ESP32 DevKit

Der ESP32-C3 Super Mini (etwa 22 × 18 mm, USB-C) reicht ebenfalls: Er hat genug Speicher für HTTPS und den Flash-Puffer und 13 nutzbare GPIOs, von denen das Terminal 10 braucht. Die Firmware ist dieselbe; in `config.h` wird nur die Zeile `#define BOARD_C3_SUPERMINI` aktiviert.

| Anschluss | ESP32-C3 Super Mini |
| --- | --- |
| RC522 SCK, MISO, MOSI, SDA (CS), RST | GPIO4, 5, 6, 7, 10 – RC522 an 3V3 |
| LCD SDA, SCL | GPIO8, 9 über den Pegelwandler; LCD-VCC an 5V |
| LED grün, rot | GPIO0, 1 (je 330 Ω) |
| Summer | GPIO3 → 1 kΩ → BC547 |
| frei lassen | GPIO2 (Boot-Pin), GPIO20/21 (UART; Pin 21 liegt am Quarz) |

GPIO8 und GPIO9 sind Boot-Pins und müssen beim Start auf high liegen; die Pull-ups des I²C-Busses sorgen dafür. In der Arduino IDE das Board **ESP32C3 Dev Module** wählen und **USB CDC On Boot: Enabled** einstellen, sonst bleibt der serielle Monitor leer.

**WLAN:** Viele Super-Mini-Boards haben eine schwache Antenne und verlieren bei voller Sendeleistung die Verbindung. Die Firmware stellt deshalb 8,5 dBm ein (`WLAN_SENDELEISTUNG` in `config.h`); bei gutem Empfang geht auch mehr. Hilft das nicht: die Stiftleiste an Pin 21 weglassen, das Terminal näher am Access Point montieren oder ein Board einer anderen Charge nehmen. Beim Kauf auf Boards mit Flash-Speicher achten (es gibt Exemplare ohne).

**Gehäuse:** `gehaeuse_tapgrid_c3.svg` (Laser) bzw. `gehaeuse/3d/stl/tapgrid3d_c3_*.stl` (3D-Druck) – wie die ESP32-Variante, nur mit kleinerer Halterung für das Board, USB-C nach unten.
