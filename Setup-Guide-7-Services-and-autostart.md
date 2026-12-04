## 7. Services and autostart

All parts run as system services under the user `tapgrid` and start by themselves after every power-on, without a desktop. Which ones are switched on is set by `tapgrid-rolle` (5.2); `tapgrid-rolle` without arguments shows the status.

| Service | Task |
| --- | --- |
| `tapgrid-web` + `nginx` | web interface and interface for terminals and phones (server) |
| `tapgrid-terminal` | touch terminal without desktop |
| `tapgrid-terminal-lcd` | LCD 1602 terminal |
| `tapgrid-rtc` | sets the system time from the DS3231 at start |
| `tapgrid-puffer` | mounts the offline buffer TGPUFFER (clients, 7.6) |
| `tapgrid-sicherung.timer` | nightly backup (server, 8.1) |
| `tapgrid-spiegel` | mirroring to an external database (optional, 5.7) |

Every service restarts 3 seconds after a crash. Status and error messages: `systemctl status <service>` and `journalctl -u <service> -n 50`.

### 7.1 Web interface

```bash
systemctl status tapgrid-web nginx --no-pager    # expected: active (running)
curl -k -o /dev/null -w "%{http_code}\n" https://localhost/login     # 200 = running
```

`502 Bad Gateway` in the browser means: nginx is running, `tapgrid-web` is not.

### 7.2 Touch terminal without desktop

Without a desktop, the terminal draws directly on the display: via the graphics driver (Qt platform `eglfs`), without it via the frame buffer (`linuxfb`). It chooses by itself. The service takes over the first text console (tty1), so no login appears on the display. At start the journal shows “Anzeige ohne Desktop: eglfs”.

If the display stays black or the start aborts with “Could not open display”: `sudo apt install -y libgbm1 libdrm2 libegl1` and reboot. If that does not help, add the line `Environment=QT_QPA_PLATFORM=linuxfb` under `[Service]` with `sudo systemctl edit tapgrid-terminal`. If the terminal reports “Kein Bildschirm angeschlossen” (no screen connected), the Pi does not detect a DSI/HDMI display; for an LCD 1602 the role `…-lcd` is the right one.

### 7.3 Maintenance on the terminal

Tapping the top left 5× ends the touch terminal; the service restarts it after 3 seconds. For maintenance via SSH, stop it and start it again afterwards:

```bash
sudo systemctl stop tapgrid-terminal          # or tapgrid-terminal-lcd; reader, LEDs and display are free
sudo systemctl start tapgrid-terminal
```

The log is in the journal: `journalctl -u tapgrid-terminal -n 100`.

### 7.4 LCD terminal

Runs the same on clients and on a server with LCD (role `client-lcd` or `server-lcd`). On the server it books directly into the database, on clients via HTTPS on the server. The service does not write log files to the SD card.

```bash
journalctl -u tapgrid-terminal-lcd -f        # expected: “RFID-Leser bereit (RC522 v0x92)”
```

If the LCD still shows an old time, no service is writing to it: `anzeige = lcd1602` is missing in `config.ini`, or the service is not running.

### 7.5 Mirror service

Setting up and switching on: 5.7.

### 7.6 Client: offline buffer that survives a power failure

If the server or the network cannot be reached, the client buffers entries and submits them as soon as the server responds again. So that these entries also survive a power failure or restart of the client although the SD card is write-protected (7.7), the client gets a small storage area of its own called `TGPUFFER` (64 MB). Only this area is written to, only during an outage, and every entry is saved permanently right away.

Two options:

**a) Partition on the SD card (recommended).** Shut down the client, remove the SD card and connect it with a USB card reader to the server (or another Linux computer with the package `tapgrid-raspberry`). The card must have been booted in the client at least once.

```bash
lsblk                                            # find the card reader: check the size!
sudo tapgrid-puffer-einrichten sd /dev/sdb
```

The script shrinks the system partition of the card by 64 MB and creates `TGPUFFER` behind it; the data on the card is kept. It asks for confirmation first and never changes the disk of the running system. Careful on the server: its SSD is also connected via USB (usually `/dev/sda`), so the card reader is usually `/dev/sdb`.

**b) USB stick.** Plug a small USB stick into the client and format it (erases the stick):

```bash
lsblk
sudo tapgrid-puffer-einrichten usb /dev/sda
```

`tapgrid-rolle client-…` already switches on the service `tapgrid-puffer`, which mounts the area at start. Then reboot and check:

```bash
sudo reboot
sudo tapgrid-puffer-einrichten status        # expected: TGPUFFER eingehängt … sync … data=journal
```

The area is deliberately not mounted via `/etc/fstab`, because the overlay file system would otherwise write-protect it as well. Nothing needs to be changed in `config.ini` (`puffer = /var/lib/tgpuffer/puffer.jsonl` is the default). If `TGPUFFER` is missing, the terminal still runs and buffers in RAM only; the status line then shows “Buffer in RAM only (TGPUFFER missing)”.

Time of buffered entries: if the client has had contact with the server since it started, it keeps counting with the server's time. If the client restarts during an outage, its clock is only reliable if it is synchronised (4.7). Otherwise it remembers how long ago the entry was made and dates it using the server time at the first contact. If that is not possible either (another restart in between), the entry arrives with the note “submitted after being offline – terminal time uncertain, please check” and should be checked in the monthly view.

### 7.7 Client: write-protect the SD card

Once the client is fully set up and tested, switch on the overlay file system. After that the Pi writes nothing to the SD card except into the buffer area from 7.6; all other changes go to RAM and are gone after a restart. Power failures can then no longer damage the card.

```bash
sudo raspi-config     # Performance Options → Overlay File System → Yes, boot partition write-protected → Yes
sudo reboot
```

Check: `findmnt /` then shows `overlay`, `findmnt /var/lib/tgpuffer` shows the buffer area with `rw`.

Changes later (updates, new token, other server address): switch off the overlay in the same menu, restart, make the change, switch the overlay on again, restart.
