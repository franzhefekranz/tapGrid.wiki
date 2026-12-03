## 12. ESP32 terminal (WiFi)

Instead of a Raspberry Pi, an ESP32 can also serve as a client terminal. Like the Pi clients it records entries on the server via HTTPS with its own token, shows the messages on an LCD 1602 and gives the same signals via LEDs and buzzer. Advantages: parts for about €15, no operating system and no SD card, starts within a few seconds, and buffered entries survive even a power failure in flash memory. There is no touch display in this variant.

| Part | Note |
| --- | --- |
| ESP32 DevKit (ESP32-WROOM-32, 30 or 38 pins) | with USB port; “ESP32 Dev Module” in the Arduino IDE |
| RC522 RFID module 13.56 MHz | as for the Pi |
| LCD 1602 with I²C adapter (PCF8574) | address 0x27 or 0x3F |
| I²C level shifter (BSS138, 2 channels) | or remove the pull-up resistors on the LCD adapter |
| LED green and red, 2× 330 Ω, BC547, 1 kΩ, buzzer 5 V | as for the Pi |
| USB power supply 5 V / 1 A and USB cable | micro USB or USB-C, depending on the board |
| Enclosure `gehaeuse_tapgrid_esp32.svg` | 110 × 135 × 38 mm, 2 mm plywood |

### 12.1 Wiring

![Figure 4: Circuit diagram of the ESP32 terminal](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_esp32_schaltplan.png)

The ESP32 works with 3.3 V, so the RC522 is connected to 3V3. The LCD needs 5 V (pin VIN or 5V, supplied by the USB port), but the resistors on its adapter pull the I²C lines up to 5 V. Put a level shifter in between, or remove the two pull-up resistors on the adapter; the internal pull-ups of the ESP32 are sufficient for the short cable. The GPIO numbers are printed on the board; the position of the pins differs between 30-pin and 38-pin boards.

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

### 12.5 Enclosure

![Figure 5: Cutting layout of the ESP32 enclosure (110 × 135 × 38 mm)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_gehaeuse_esp32.png)

The front is the same as for the LCD variant. Glue the three holding strips to the inside of the back panel: centred behind the RFID area, with the open end pointing down. Use the ESP32 board as a template while gluing. The board lies between the strips with the pin headers facing forward and is secured with a drop of hot glue. The USB cable runs down through the opening in the back panel.

### 12.6 Troubleshooting

| Problem | Check / solution |
| --- | --- |
| LCD stays empty or shows boxes | contrast potentiometer on the adapter, `LCD_ADRESSE`, level shifter or pull-ups |
| “! Server offline”, serial monitor reports an SSL error | `ca.crt` pasted completely? Is the IP address in `SERVER_URL` contained in the certificate? Is the time available? |
| “Error HTTP 401” | wrong token or terminal blocked (web interface → **Terminals**) |
| Card is not read | RC522 on 3V3, SPI lines according to the diagram; the serial monitor shows the version (0x00 or 0xFF = wiring) |
| “No time yet” | `NTP_SERVER` must be reachable; chrony on the server allows your own network (4.6) |
