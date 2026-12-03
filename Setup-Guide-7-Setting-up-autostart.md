## 7. Setting up autostart

After this step both start by themselves after every power-on: the web interface as a system service and the terminal after the automatic desktop login.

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

### 7.4 LCD client: terminal as a service

```bash
sudo cp ~/tapgrid/systemd/tapgrid-terminal-lcd.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-terminal-lcd
journalctl -u tapgrid-terminal-lcd -f        # watch messages live
```

The service restarts by itself after a crash and writes no log files to the SD card.

### 7.5 Server: mirror service (only with 5.7)

```bash
sudo cp ~/tapgrid/systemd/tapgrid-spiegel.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-spiegel
```

The state is shown in the web interface under **Settings → Mirroring to an external database**: green “In sync” with backlog 0, red with an error message if the target is unreachable. To switch off mirroring: `python3 -m zeit.spiegel --aus` and disable the service.

### 7.6 Client: write-protecting the SD card

When the client is completely set up and tested, switch on the overlay file system. After that the Pi no longer writes to the SD card; all changes go to RAM and are gone after a restart. Power failures can then no longer damage the card.

```bash
sudo raspi-config     # Performance Options → Overlay File System → Yes, boot partition write-protected → Yes
sudo reboot
```

Check: `findmnt /` then shows `overlay`. The offline buffer is in RAM anyway (`/dev/shm`); entries made during a network failure are therefore lost if the client loses power.

Changes later (updates, new token, other server address): switch off the overlay in the same menu, restart, make the change, switch the overlay on again, restart.
