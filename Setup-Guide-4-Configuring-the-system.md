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

### 4.2 SPI, desktop autologin and screen blanking

```bash
sudo raspi-config nonint do_spi 0          # enable SPI (for the RC522)
sudo raspi-config nonint do_boot_behaviour B4   # desktop with automatic login
sudo raspi-config nonint do_blanking 1     # screen blanking off
```

The same can be done interactively with `sudo raspi-config` under **Interface Options → SPI**, **System Options → Boot / Auto Login → Desktop Autologin** and **Display Options → Screen Blanking → No**. Without this setting the display switches off after about ten minutes without touch, and employees see nothing when clocking. Restart afterwards.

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

On the LCD client (Lite, without desktop), desktop autologin, screen blanking and 4.1/4.3 do not apply.

### 4.3 Rotating the screen (only if needed)

If the picture is upside down after mounting: on the desktop choose **Menu → Preferences → Screen Configuration → Screen → DSI-1 → Orientation** and **Apply**. Under Bookworm the touch input is rotated as well if **Touchscreen** is ticked in the layout editor.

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
sudo apt purge -y fake-hwclock
sudo sed -i '/systemd/,+2 s/^/#/' /lib/udev/hwclock-set     # comment out the block 'if [ -e /run/systemd/system ]'
sudo hwclock -w        # write the current (internet) time to the RTC
sudo hwclock -r        # check
```

chrony sets the time from the internet, writes it to the RTC regularly and passes it on to the terminals in the network, even if the internet fails:

```bash
sudo apt install -y chrony
sudo cp ~/tapgrid/systemd/chrony-server.conf /etc/chrony/conf.d/tapgrid.conf
sudo systemctl restart chrony
chronyc tracking       # Leap status: Normal
```

In `chrony-server.conf` restrict the `allow` lines to your own network, e.g. `allow 192.168.178.0/24`.

### 4.7 Client: time from the server

```bash
sudo apt install -y chrony
sudo cp ~/tapgrid/systemd/chrony-client.conf /etc/chrony/conf.d/tapgrid.conf
sudo systemctl restart chrony
chronyc sources        # the line with ^* points to the server
```

`chrony-client.conf` contains `tapgrid.local`; adapt it for another name or a fixed IP. Live entries are recorded by the server with its own time anyway; the client's clock only matters for entries it buffers during a network failure, and for the display.
