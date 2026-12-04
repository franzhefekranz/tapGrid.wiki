## 4. Configuring the system

Switch on the Pi. The display may stay black at the first start until section 4.1 is done; the setup then continues via SSH (or with an HDMI monitor). First update the system:

```bash
sudo apt update && sudo apt full-upgrade -y
```

### 4.1 Display driver

Open the file `/boot/firmware/config.txt`:

```bash
sudo nano /boot/firmware/config.txt
```

Add at the end under `[all]` (the line `dtoverlay=vc4-kms-v3d` is usually already in the file; then do not add it twice):

```bash
dtoverlay=vc4-kms-v3d
dtoverlay=vc4-kms-dsi-7inch
```

This is the setting from the Waveshare wiki for the 4.3" DSI display with 800 × 480 ([Waveshare wiki 43H-800480](https://waveshare.com/wiki/43H-800480-IPS)). On the Pi 5, DSI1 is the recommended connector; only if the display is connected to DSI0 is the second line `dtoverlay=vc4-kms-dsi-7inch,dsi0`. Save (Ctrl+O, Enter, Ctrl+X) and restart: `sudo reboot`. Touch then works without any further driver.

Newer Waveshare models labelled **4.3-DSI-TOUCH-A** (480 × 800, portrait) need a different driver. If your display carries this label, follow the [guide for 4.3-DSI-TOUCH-A](https://docs.waveshare.com/4.3-DSI-TOUCH-A/User-Guide-Rpi) instead of the two lines above.

### 4.2 SPI and screen blanking

```bash
sudo raspi-config nonint do_spi 0          # enable SPI (for the RC522)
sudo raspi-config nonint do_boot_behaviour B1   # text console, no automatic login
sudo raspi-config nonint do_blanking 1     # screen blanking off
```

The same can be done interactively with `sudo raspi-config` under **Interface Options → SPI**, **System Options → Boot / Auto Login → Console** and **Display Options → Screen Blanking → No**. Without the last setting the display may switch off after about ten minutes without touch, and employees see nothing when clocking. Then restart.

Check whether SPI is active:

```bash
ls /dev/spidev0.*        # expected: /dev/spidev0.0  /dev/spidev0.1
```

With LCD 1602 or DS3231, also enable I²C and search for the devices:

```bash
sudo raspi-config nonint do_i2c 0
sudo apt install -y i2c-tools
i2cdetect -y 1          # expected: 27 (or 3f) for the LCD, 68 for the DS3231
```

Without a touch display (LCD client, server with LCD or without any terminal), screen blanking and 4.1/4.3 do not apply.

### 4.3 Rotating the screen (only if needed)

If the picture is upside down after installation: enter `drehung = 180` (also 90 or 270) under `[terminal]` in `/etc/tapgrid/config.ini` and restart the terminal (`sudo systemctl restart tapgrid-terminal`). Picture and touch are rotated together.

### 4.4 Fixed address in the network

To make the web interface always reachable at the same address, the easiest way is to assign a fixed address for `tapgrid` in the router (e.g. FRITZ!Box: Home Network → Network → device → “Always assign this network device the same IPv4 address”). Alternatively directly on the Pi with NetworkManager (adapt the addresses to your network):

```bash
nmcli con show                         # find the name of the connection, e.g. "Wired connection 1"
sudo nmcli con mod "Wired connection 1" ipv4.method manual \
  ipv4.addresses 192.168.178.50/24 ipv4.gateway 192.168.178.1 ipv4.dns 192.168.178.1
sudo nmcli con up "Wired connection 1"
```

### 4.5 Time

Entries are only as accurate as the clock of the Pi. With a network connection the Pi sets the time automatically via the internet; check with:

```bash
timedatectl          # expected: your time zone, System clock synchronized: yes
```

A Raspberry Pi 4 has no clock with a battery of its own. If it starts without internet, the time is wrong, and all entries until synchronisation would be wrong. That is why the server gets the DS3231 (4.6) and passes its time on to the terminals (4.7).

### 4.6 Server: setting up the DS3231 and time source for the terminals

Add to `/boot/firmware/config.txt` under `[all]` and restart:

```bash
dtoverlay=i2c-rtc,ds3231
```

Afterwards `i2cdetect -y 1` shows “UU” at address 68 (used by the driver). Remove the substitute clock of Raspberry Pi OS and let the clock be read at startup:

```bash
sudo apt install -y util-linux-extra     # contains hwclock (missing in Raspberry Pi OS Lite)
sudo apt purge -y fake-hwclock
sudo hwclock -w        # write the current (internet-set) time to the RTC
sudo hwclock -r        # check
```

The service `tapgrid-rtc`, which sets the system time from the RTC at every start, comes with the package `tapgrid-raspberry`; `tapgrid-rolle` switches it on (5.2).

chrony sets the time from the internet, regularly writes it to the RTC and passes it on to the terminals in the network, even if the internet fails. The template comes with the package, so do this after the installation (5.1):

```bash
sudo apt install -y chrony
sudo cp /usr/share/tapgrid-raspberry/chrony-server.conf /etc/chrony/conf.d/tapgrid.conf
sudo systemctl restart chrony
chronyc tracking       # Leap status: Normal
```

In `/etc/chrony/conf.d/tapgrid.conf` restrict the `allow` lines to your own network, e.g. `allow 192.168.178.0/24`.

### 4.7 Client: time from the server

After installing the package (5.1):

```bash
sudo apt install -y chrony
sudo cp /usr/share/tapgrid-raspberry/chrony-client.conf /etc/chrony/conf.d/tapgrid.conf
sudo systemctl restart chrony
chronyc sources        # line with ^* points to the server
```

`/etc/chrony/conf.d/tapgrid.conf` contains `tapgrid.local`; adapt it for a different name or a fixed IP. The server records live entries with its own time anyway; the client's clock only matters for entries it buffers during a network failure, and for the display. The line `rtcsync` in the file tells the system that the clock is set; this is how the terminal recognises a reliable time for the buffer (7.6).

### 4.8 Server: remote desktop on demand (XFCE and xrdp)

The server starts without a graphical interface; the terminal runs on a connected touch display or LCD. If you still want a desktop for administration (web interface in a browser on the Pi, files, terminal window), open it only when needed via remote desktop from a PC. The Pi itself shows nothing.

*a) Install packages:* with `--no-install-recommends`, otherwise the login screen `lightdm` comes along and would open a graphical interface at startup. `xorgxrdp` is the graphics part of xrdp and must be included explicitly.

```bash
sudo apt install -y --no-install-recommends xfce4 xfce4-terminal xfce4-taskmanager \
     thunar mousepad dbus-x11 xrdp xorgxrdp fonts-dejavu adwaita-icon-theme
sudo apt install -y chromium                     # browser (optional)
```

*b) No desktop at startup:* the Pi stays in text mode, even if a login screen gets installed later.

```bash
sudo systemctl set-default multi-user.target
systemctl get-default                            # must show multi-user.target
```

*c) Set up xrdp:* XFCE as the session, access to the certificate, enable the service.

```bash
echo xfce4-session > ~/.xsession                 # for every user who logs in
sudo adduser xrdp ssl-cert
sudo systemctl enable --now xrdp
systemctl status xrdp                            # active (running)
```

*d) Stop the “Authentication required” prompt:* without this rule, XFCE asks for the password for a “color managed device” at every login in the remote session. Create the file `/etc/polkit-1/rules.d/45-xrdp-colord.rules` (`sudo nano …`):

```javascript
polkit.addRule(function(action, subject) {
    if (action.id.indexOf("org.freedesktop.color-manager.") == 0 && subject.isInGroup("sudo")) {
        return polkit.Result.YES;
    }
});
```

*e) Connect:* on the PC with Remote Desktop Connection (Windows: `mstsc`, Linux: Remmina, macOS: Windows App) to `tapgrid` (port 3389), session **Xorg**, user name and password of the Pi. Logging out via the XFCE menu ends the session; just closing the window leaves it running.

The resolution is set by the PC, not the Pi. Windows: before connecting, click **Show Options → Display** and choose the size, and save it as an `.rdp` file with **Save As**; there you can also enter values such as `desktopwidth:i:1600`, `desktopheight:i:900` and `smart sizing:i:1` (picture adapts to the window size). Remmina: **Resolution** in the profile, or **Dynamic resolution update** in the session. A new resolution only applies after logging out via the XFCE menu and connecting again. If the text is too small: increase **Settings → Appearance → Fonts → DPI**, e.g. to 120.

If the window stays black after logging in or closes immediately: check `~/.xsession` and look at the messages (`cat ~/.xsession-errors`, `sudo journalctl -u xrdp-sesman`). Open port 3389 only within the company network, never to the internet.
