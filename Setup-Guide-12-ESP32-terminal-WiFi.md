## 12. ESP32 terminal (WiFi)

Instead of a Raspberry Pi, an ESP32 can also serve as a client terminal. Like the Pi clients it records entries on the server via HTTPS with its own token, shows the messages on an LCD 1602 and gives the same signals via LEDs and buzzer. Advantages: parts for about €15, no operating system and no SD card, starts within a few seconds, and buffered entries survive even a power failure in flash memory. There is no touch display in this variant.

| Part | Note |
| --- | --- |
| ESP32 DevKit (ESP32-WROOM-32, 30 or 38 pins) | with USB connector; “ESP32 Dev Module” in the Arduino IDE; smaller and cheaper: ESP32-C3 Super Mini (12.7) |
| RC522 RFID module 13.56 MHz | as for the Pi |
| LCD 1602 with I²C adapter (PCF8574) | address 0x27 or 0x3F |
| I²C level shifter (BSS138, 2 channels) | or remove the pull-up resistors on the LCD adapter |
| LED green and red, 2× 330 Ω, BC547, 1 kΩ, buzzer 5 V | as for the Pi |
| USB power supply 5 V / 1 A and USB cable | micro USB or USB-C, depending on the board |
| Enclosure `gehaeuse_tapgrid_esp32.svg` | 110 × 135 × 38 mm, 2 mm plywood |

### 12.1 Wiring

![Figure 4: Circuit diagram of the ESP32 terminal](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_esp32_schaltplan.png)

The ESP32 works with 3.3 V, so the RC522 is connected to 3V3. The LCD needs 5 V (pin VIN or 5V, supplied by the USB port), but the resistors on its adapter pull the I²C lines up to 5 V. Put a level shifter in between, or remove the two pull-up resistors on the adapter; the internal pull-ups of the ESP32 are sufficient for the short cable. The GPIO numbers are printed on the board; the position of the pins differs between 30-pin and 38-pin boards.

**ST7789 colour display instead of LCD 1602:** In `config.h` enable the line `#define ANZEIGE_ST7789` and additionally install the libraries “Adafruit ST7735 and ST7789 Library” and “Adafruit GFX Library” in the Arduino IDE. The display sits on the RC522's SPI bus with its own CS and needs neither a level shifter nor I²C. It shows the same screens as on the Pi (Figure 1d); umlauts are transliterated (ä → ae) because the library fonts only know ASCII.

| Display | ESP32 DevKit | ESP32-C3 Super Mini |
| --- | --- | --- |
| VCC, GND | 3V3, GND | 3V3, GND |
| SCL, SDA | GPIO18, 23 (as RC522 SCK, MOSI) | GPIO4, 6 (as RC522 SCK, MOSI) |
| CS | GPIO13 | GPIO9 (instead of LCD SCL) |
| DC | GPIO4 | GPIO8 (instead of LCD SDA) |
| RES | GPIO16 | to 3V3 |
| BLK | GPIO17 | to 3V3 |

Size and orientation are set by `TFT_BREITE`, `TFT_HOEHE` and `TFT_DREHUNG` in `config.h`.

### 12.2 Preparing the server

1. The server certificate must contain the IP address of the server (section 5.5, second parameter of `zertifikat.sh`). The ESP32 cannot resolve `.local` names; it connects via the fixed IP address.
2. In the web interface, create a new terminal under **Terminals** (e.g. “ESP32 workshop”) and note the token.
3. Show and copy the content of `/etc/tapgrid/tls/ca.crt`: `cat /etc/tapgrid/tls/ca.crt`.

### 12.3 Uploading the firmware

1. Install Arduino IDE 2, enter `https://espressif.github.io/arduino-esp32/package_esp32_index.json` under **File → Preferences → Additional boards manager URLs** and install **esp32** by Espressif in the boards manager (version 3.0 or newer).
2. In the library manager, install **MFRC522** and **LiquidCrystal I2C** (Frank de Brabander).
3. Open the folder `client_esp32/tapgrid_esp32/`, copy `config.example.h` to `config.h` and fill it in: WiFi, `SERVER_URL` with the IP address, `NTP_SERVER`, token, name and the content of `ca.crt`.
4. Choose the board **ESP32 Dev Module** and the USB port, **Upload**.
5. The serial monitor (115200 baud) shows the I²C address of the LCD, the version of the RC522, the WiFi address and the time. If the LCD address is not 0x27, change `LCD_ADRESSE` in `config.h` and upload again.

The terminal then shows date, time and “Hold card here”; under **Terminals** it appears as online. The language follows the default language of the server unless `SPRACHE` is set in `config.h`. After changes to the LCD texts in `i18n/texte.csv`, `python3 tools/esp32_texte.py` regenerates the file `texte.h`; then upload the firmware again.

### 12.4 Behaviour in operation

| Situation | Display |
| --- | --- |
| Idle | weekday, date, time; below it the greeting from the settings or “Hold card here” |
| Entry | as on the LCD terminal with a Pi: type, time, name, then today and balance |
| Server not reachable | “Saved” with the time; when idle “Buffered: n”. Up to 300 entries stay in flash and are submitted every 15 seconds as soon as the server answers again |
| No WiFi | “! No WiFi”; the ESP32 reconnects by itself |
| No time | “No time yet”: without the time it cannot buffer; check the NTP server and the network |

Figure 12a shows the firmware flow as a program flowchart: `setup()` runs once after power-on, `loop()` runs continuously afterwards, `karteGelesen()` for every new card. The code is commented in detail in `client_esp32/tapgrid_esp32/tapgrid_esp32.ino`; background information is in `docs/ENTWICKLER.md` (German).

![Figure 12a: Program flowchart of the ESP32 firmware](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_esp32_ablauf.png)

### 12.5 Enclosure

![Figure 5: Cutting layout of the ESP32 enclosure (110 × 135 × 38 mm)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_gehaeuse_esp32.png)

The front is the same as for the LCD variant. The three holding strips are glued to the inside of the back panel: centred behind the RFID area, open end facing down. The ESP32 board serves as a template when gluing. The board lies between the strips with the pin headers facing forward and is secured with a drop of hot glue. The USB cable runs down through the cable opening in the bottom and the cable cover.

### 12.6 Troubleshooting

| Problem | Check / solution |
| --- | --- |
| LCD stays empty or shows boxes | contrast potentiometer on the adapter, `LCD_ADRESSE`, level shifter or pull-ups |
| “! Server offline”, serial monitor reports an SSL error | `ca.crt` pasted completely? Is the IP address in `SERVER_URL` contained in the certificate? Is the time available? |
| “Error HTTP 401” | wrong token or terminal blocked (web interface → **Terminals**) |
| Card is not read | RC522 on 3V3, SPI lines according to the diagram; the serial monitor shows the version (0x00 or 0xFF = wiring) |
| “No time yet” | `NTP_SERVER` must be reachable; chrony on the server allows your own network (4.6) |
| ESP32-C3 Super Mini does not find the Wi-Fi or loses it | `WLAN_SENDELEISTUNG` in `config.h` (12.7); do not fit the header pin at pin 21; move closer to the access point |

### 12.7 ESP32-C3 Super Mini instead of ESP32 DevKit

The ESP32-C3 Super Mini (about 22 × 18 mm, USB-C) is sufficient as well: it has enough memory for HTTPS and the flash buffer and 13 usable GPIOs, of which the terminal needs 10. The firmware is the same; in `config.h` you only enable the line `#define BOARD_C3_SUPERMINI`.

| Connection | ESP32-C3 Super Mini |
| --- | --- |
| RC522 SCK, MISO, MOSI, SDA (CS), RST | GPIO4, 5, 6, 7, 10 – RC522 to 3V3 |
| LCD SDA, SCL | GPIO8, 9 via the level shifter; LCD VCC to 5V |
| LED green, red | GPIO0, 1 (330 Ω each) |
| Buzzer | GPIO3 → 1 kΩ → BC547 |
| leave unused | GPIO2 (boot pin), GPIO20/21 (UART; pin 21 is next to the crystal) |

GPIO8 and GPIO9 are boot pins and must be high at startup; the I²C pull-ups take care of that. In the Arduino IDE select the board **ESP32C3 Dev Module** and set **USB CDC On Boot: Enabled**, otherwise the serial monitor stays empty.

**Wi-Fi:** many Super Mini boards have a weak antenna and lose the connection at full transmit power. The firmware therefore sets 8.5 dBm (`WLAN_SENDELEISTUNG` in `config.h`); with good reception more is possible. If that does not help: leave out the header pin at pin 21, mount the terminal closer to the access point or use a board from a different batch. When buying, make sure the boards have flash memory (some do not).

**Enclosure:** `gehaeuse_tapgrid_c3.svg` (laser) or `gehaeuse/3d/stl/tapgrid3d_c3_*.stl` (3D printing) – like the ESP32 variant, only with a smaller holder for the board, USB-C pointing down.
