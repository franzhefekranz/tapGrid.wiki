## 6. Testing

Run all commands in the `~/tapgrid` folder.

### 6.1 RFID reader

```bash
python3 -m zeit.rfid_mfrc522
```

Expected: `RC522 Version: 0x92 – Karte vorhalten`. Original chips report 0x91 or 0x92, clones often 0x12, 0x88 or 0xB2; these work too. When you hold a card, `UID: 04A1B2C3` or similar appears. **Note these UIDs** if you want to assign cards in advance. Quit with Ctrl+C.

| Output | Cause |
| --- | --- |
| `RC522 antwortet nicht (VersionReg=0x00)` or `0xFF` | Stop the terminal service first (`sudo systemctl stop tapgrid-terminal tapgrid-terminal-lcd`); check the wiring by the labels (usually MISO/MOSI swapped, SDA not on pin 24 or 3.3 V missing); is the pin header soldered to the RC522? Connect RST to 3.3 V as a test. SPI loopback test: bridge MISO (pin 21) and MOSI (pin 19) on the Pi, `python3 -c "import spidev; s = spidev.SpiDev(); s.open(0, 0); print(s.xfer2([0x12, 0x34]))"` must show `[18, 52]` – then the Pi is fine and the module is probably defective |
| `No such file or directory: /dev/spidev0.0` | SPI not enabled (4.2) or no restart |
| Version ok, but no UID | the card is not a 13.56 MHz type (e.g. 125 kHz card) or too far away |

### 6.2 Terminal

Start via SSH or at the text console; the terminal appears full screen on the Pi's display (without desktop):

```bash
cd ~/tapgrid
python3 -m terminal.terminal
```

The terminal starts in full screen with a clock and the hint “Please hold your card here”. At the bottom it says “RFID reader ready”. Hold a card that is not yet assigned: the screen turns red (“Unknown card”), the red LED lights up and the buzzer gives a long tone. To quit: tap the top left 5× quickly or press Ctrl+Q.

![Figure 2: Terminal after starting](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild02.png)

**LCD client:** instead of the touch terminal start `python3 -m terminal.headless` (also works via SSH). The display shows “tapGrid starting”, then date, time and “Hold card here”. If it stays empty or shows only boxes: turn the contrast potentiometer and check `lcd_adresse`. If line 2 says “! Server offline”, the address, token or `ca.crt` is wrong (message in the console). Quit with Ctrl+C.

### 6.3 Web interface

```bash
# on the server: start the application in the foreground (nginx is already running, 5.5)
cd ~/tapgrid && python3 -m waitress --listen=127.0.0.1:8080 web.app:app
```

Open `https://tapgrid.local` (or the IP address) in the browser on the PC and log in with the admin account. Then in this order:

1. **Settings**: enter company name, federal state and default language, save.
2. **Employees → + New employee**: create yourself as a test.
3. **Cards**: assign the unknown card read in 6.2 to the test employee.
4. Start the terminal again, hold the card: green “CLOCK IN”.
5. Check the entry in the web interface under **My times** of the test employee.

Then quit both programs with Ctrl+C or Ctrl+Q; autostart takes over for permanent operation.
