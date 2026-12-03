## 9. Troubleshooting

### Terminal and hardware

| Problem | Check / solution |
| --- | --- |
| Display stays black | lines in `config.txt` (4.1), DSI cable the right way round and latched; on the Pi 5 DSI1 or `,dsi0` |
| Display shows a picture, touch does not work | check the display model (4.3-DSI-TOUCH-A needs its own driver); restart |
| Display switches off after a few minutes | screen blanking off (4.2), restart |
| Terminal does not start automatically | `systemctl status tapgrid-terminal`, `journalctl -u tapgrid-terminal -n 50`; black display: notes in 7.2 |
| “RFID reader error” on the terminal | run `python3 -m zeit.rfid_mfrc522` (6.1); stop the terminal first (7.3), otherwise the reader is busy |
| Card is not read through the wood | RC522 directly on the inside of the front? Metal nearby? Hold the card flat and centred |
| Buzzer/LEDs not working | Polarity of the LEDs, BC547 connections; search the journal (`journalctl -u tapgrid-terminal`) for “GPIO-Rückmeldung deaktiviert” |
| Web interface not reachable | `systemctl status tapgrid-web`, `journalctl -u tapgrid-web -n 50`; check the IP address with `hostname -I`; `.local` names do not work in every network, then use the IP |
| Wrong time | `timedatectl`; internet access; Pi 4 without internet: RTC module (4.5) |
| Admin password forgotten | via SSH: `python3 -c "import sys;sys.path.insert(0,'.');from zeit import db;from werkzeug.security import generate_password_hash as h;c=db.connect();c.execute(\"update users set pw_hash=?,pw_aendern=1 where username='admin'\",(h('NeuesPasswort1'),));c.commit()"` in the `~/tapgrid` folder |

### Server, clients and network

| Problem | Check / solution |
| --- | --- |
| Client: “Server NOT reachable – Certificate invalid” | `ca.crt` missing or from another CA; the server address must match the certificate (name or IP from 5.5) |
| Client: “Terminal not authorised on the server” | wrong token or terminal blocked (web interface → **Terminals**) |
| Client buffers although the server is running | `curl` test from 5.6; is nginx running? (`systemctl status nginx`) |
| Changes on the client gone after restart | Overlay is on (intended); switch it off to make changes (7.7) |
| Status line “Buffer in RAM only” | `~/tapgrid/tools/puffer_einrichten.sh status`; `systemctl status tapgrid-puffer`; create the area (7.6) |
| Entry with “terminal time uncertain” | The client was offline, was restarted and had no set clock; check and correct the time |
| LCD stays empty | contrast potentiometer, `i2cdetect -y 1`, `lcd_adresse` in `config.ini` |
| `hwclock: command not found` | `sudo apt install -y util-linux-extra` |
| `hwclock: Cannot access the Hardware Clock` | line `dtoverlay=i2c-rtc,ds3231` missing or I²C wiring |
| Mirroring red in the settings | credentials in `[spiegel]`, firewall/port of the external database, `journalctl -u tapgrid-spiegel -n 50` |
| Browser shows “502 Bad Gateway” | nginx runs, the application does not: `systemctl status tapgrid-web` |

Useful commands:

```bash
hostname -I                               # IP address of the Pi
vcgencmd measure_temp                     # temperature (below 70 °C in the enclosure)
vcgencmd get_throttled                    # 0x0 = power supply OK
journalctl -u tapgrid-terminal -f              # or tapgrid-terminal-lcd
```

Sources for the display setup: [Waveshare wiki 4.3inch DSI LCD](https://waveshare.com/wiki/4.3inch_DSI_LCD), [Waveshare wiki 43H-800480](https://waveshare.com/wiki/43H-800480-IPS).
