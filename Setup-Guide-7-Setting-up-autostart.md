## 7. Setting up autostart

After this step both start automatically every time the Pi is switched on: the web interface as a system service, and the terminal – with touch display after the automatic desktop login (7.2), with LCD as a service without desktop (7.4).

### 7.1 Web interface as a service

```bash
sudo cp ~/tapgrid/systemd/tapgrid-web.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-web
systemctl status tapgrid-web        # expected: active (running)
```

For a username other than `pi`, adapt `User=` and `WorkingDirectory=` in the file first. After a crash the service restarts after 3 seconds. Show error messages: `journalctl -u tapgrid-web -n 50`.

### 7.2 Terminal after login

First create a start script that restarts the terminal after a crash:

```bash
cat > ~/tapgrid/start_terminal.sh <<'EOF'
#!/bin/sh
cd /home/pi/tapgrid
sleep 5
while true; do
  python3 -m terminal.terminal >> daten/terminal.log 2>&1
  sleep 3
done
EOF
chmod +x ~/tapgrid/start_terminal.sh
```

Then create the autostart entry:

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/tapgrid-terminal.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=tapGrid Terminal
Exec=/home/pi/tapgrid/start_terminal.sh
EOF
sudo reboot
```

After the restart the terminal appears in full screen. If it does not start, the installation uses the labwc autostart. Then set it up like this (the first line takes over the desktop's default entries so that the taskbar and background are kept):

```bash
mkdir -p ~/.config/labwc
[ -f ~/.config/labwc/autostart ] || cp /etc/xdg/labwc/autostart ~/.config/labwc/autostart
echo '/home/pi/tapgrid/start_terminal.sh &' >> ~/.config/labwc/autostart
```

According to the [Arch wiki on labwc](https://wiki.archlinux.org/title/Labwc), `~/.config/labwc/autostart` is the intended place for programs that should start with the desktop.

### 7.3 Maintenance on the terminal

Because of the restart loop, the terminal opens again 3 seconds after being closed (tap the top left 5×). For maintenance via SSH, stop it:

```bash
pkill -f start_terminal.sh; pkill -f terminal.terminal
```

After maintenance run `sudo reboot` or start the script again. The terminal's log is in `~/tapgrid/daten/terminal.log`.

### 7.4 LCD terminal (client or server): terminal as a service

```bash
sudo cp ~/tapgrid/systemd/tapgrid-terminal-lcd.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-terminal-lcd
journalctl -u tapgrid-terminal-lcd -f        # watch messages live
```

The service restarts automatically after a crash and writes no log files to the SD card. The same applies to a server with LCD; there `config.ini` contains `modus = server` and `anzeige = lcd1602`, and the terminal books directly into the database.

### 7.5 Server: mirror service (only with 5.7)

```bash
sudo cp ~/tapgrid/systemd/tapgrid-spiegel.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-spiegel
```

The state is shown in the web interface under **Settings → Mirroring to an external database**: green “In sync” with backlog 0, red with an error message if the target is unreachable. To switch off mirroring: `python3 -m zeit.spiegel --aus` and disable the service.

### 7.6 Client: offline buffer that survives a power failure

If the server or the network cannot be reached, the client buffers entries and submits them as soon as the server responds again. So that these entries also survive a power failure or restart of the client although the SD card is write-protected (7.7), the client gets a small storage area of its own called `TGPUFFER` (64 MB). Only this area is written to, only during an outage, and every entry is saved permanently right away.

Two options:

**a) Partition on the SD card (recommended).** Shut down the client, remove the SD card and connect it to the server (or another Linux computer) with a USB card reader. The card must have been started in the client at least once before.

```bash
lsblk                                            # find the card reader: check the size!
sudo ~/tapgrid/tools/puffer_einrichten.sh sd /dev/sdb
```

The script shrinks the system partition of the card by 64 MB and creates `TGPUFFER` behind it; the data on the card is kept. It asks for confirmation first and never changes the disk of the running system. Careful on the server: its SSD is also connected via USB (usually `/dev/sda`), so the card reader is usually `/dev/sdb`.

**b) USB stick.** Plug a small USB stick into the client and format it (erases the stick):

```bash
lsblk
sudo ~/tapgrid/tools/puffer_einrichten.sh usb /dev/sda
```

Then, on the client (write protection still off), set up the service that mounts the area at startup, and restart:

```bash
sudo cp ~/tapgrid/systemd/tapgrid-puffer.service /etc/systemd/system/
sudo cp ~/tapgrid/systemd/tapgrid-terminal-lcd.service /etc/systemd/system/    # LCD client only
sudo systemctl daemon-reload
sudo systemctl enable tapgrid-puffer
sudo reboot
~/tapgrid/tools/puffer_einrichten.sh status        # expected: TGPUFFER eingehängt … sync … data=journal
```

The area is deliberately not mounted via `/etc/fstab`, because the overlay file system would otherwise write-protect it as well. Nothing needs to be changed in `config.ini` (`puffer = /var/lib/tgpuffer/puffer.jsonl` is the default). If `TGPUFFER` is missing, the terminal still works and buffers in RAM only; the status line then shows “Buffer in RAM only (TGPUFFER missing)”.

Time of buffered entries: if the client has had contact with the server since it started, it keeps counting with the server's time. If the client restarts during an outage, its clock is only reliable if it is synchronised (4.7). Otherwise it remembers how long ago the entry was made and dates it using the server time at the first contact. If that is not possible either (another restart in between), the entry arrives with the note “submitted after being offline – terminal time uncertain, please check” and should be checked in the monthly view.

### 7.7 Client: write-protect the SD card

Once the client is fully set up and tested, switch on the overlay file system. After that the Pi writes nothing to the SD card except into the buffer area from 7.6; all other changes go to RAM and are gone after a restart. Power failures can then no longer damage the card.

```bash
sudo raspi-config     # Performance Options → Overlay File System → Yes, boot partition write-protected → Yes
sudo reboot
```

Check: `findmnt /` then shows `overlay`, `findmnt /var/lib/tgpuffer` shows the buffer area with `rw`.

Changes later (updates, new token, other server address): switch off the overlay in the same menu, restart, make the change, switch the overlay on again, restart.
