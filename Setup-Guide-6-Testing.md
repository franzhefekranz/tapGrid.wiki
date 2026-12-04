## 6. Testing

### 6.1 RFID reader

Stop the terminal service (otherwise the reader is busy) and query the reader directly:

```bash
sudo systemctl stop tapgrid-terminal tapgrid-terminal-lcd
sudo tapgrid-lesertest
```

Expected: `RC522 Version: 0x92 – Karte vorhalten`. Original chips report 0x91 or 0x92, clones often 0x12, 0x88 or 0xB2; these work as well. When a card is held to the reader, `UID: 04A1B2C3` or similar appears. **Note these UIDs** if you want to assign cards in advance. Exit with Ctrl+C, then start the service again (`sudo systemctl start tapgrid-terminal-lcd` or `tapgrid-terminal`).

| Output | Cause |
| --- | --- |
| `RC522 antwortet nicht (VersionReg=0x00)` or `0xFF` | terminal service still active; check the wiring against the labels (usually MISO/MOSI swapped, SDA not on pin 24 or 3.3 V missing); pin header on the RC522 soldered? Connect RST to 3.3 V for a test. SPI loopback test: bridge MISO (pin 21) and MOSI (pin 19) on the Pi, `python3 -c "import spidev; s = spidev.SpiDev(); s.open(0, 0); print(s.xfer2([0x12, 0x34]))"` must show `[18, 52]` – then the Pi is fine and the module is probably defective |
| `No such file or directory: /dev/spidev0.0` | SPI not enabled (4.2) or no restart |
| Version ok, but no UID | the card is not a 13.56 MHz type (e.g. 125 kHz card) or too far away |

### 6.2 Terminal

After `tapgrid-rolle` the terminal is already running as a service. The touch terminal appears full-screen with a clock and the hint “Please hold card to reader”; at the bottom it says “RFID reader ready”. The LCD shows date, time and “Hold card”. Hold a card that is not yet assigned: “Card unknown”, the red LED lights up, the buzzer gives a long beep.

![Figure 2: Terminal after starting](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild02.png)

View messages live:

```bash
journalctl -u tapgrid-terminal -f          # or tapgrid-terminal-lcd
```

**LCD:** if it stays empty or only shows boxes, turn the contrast potentiometer and check `lcd_adresse` (`i2cdetect -y 1`). If line 2 says “! Server offline”, the address, token or `ca.crt` is wrong (message in the journal).

### 6.3 Web interface

In the browser on the PC open `https://<hostname>.local` or `https://<IP address>` (IP with `hostname -I`) and log in with `admin` and the password from 5.4. The certificate warning disappears once the root certificate is imported (5.5). Then in this order:

1. **Settings**: enter company name, federal state and default language, save.
2. **Employees → + New employee**: create yourself as a test.
3. **Cards**: assign the unknown card read in 6.2 to the test employee.
4. Hold the card to the reader again: green “CLOCK IN”.
5. Check the entry in the web interface under **My times** of the test employee.
