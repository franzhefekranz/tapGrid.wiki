## 2. Installing the operating system

All devices run **Raspberry Pi OS Lite (64-bit)**, i.e. without a desktop. The touch terminal does not need one either: it draws directly to the display and starts as a service (7.2). A desktop for administration is available on the server on demand via remote desktop (4.8); the Pi itself starts without a graphical interface.

1. Install and start the **Raspberry Pi Imager** from raspberrypi.com on the PC.
2. **Device**: Raspberry Pi 4 (or 5). **Operating system**: Raspberry Pi OS Lite (64-bit) (under “Raspberry Pi OS (other)”). **Storage**: the SD card or the SSD in the USB adapter.
3. When asked about customisation, choose **Edit settings** and enter:
   - Hostname: `tapgrid` (the web interface will then be reachable at `https://tapgrid.local`)
   - Username `pi` and a secure password. Another name works too; then replace `pi` in all paths in this guide.
   - Wi-Fi (if there is no network cable), Wi-Fi country, e.g. `DE` or `GB`
   - Time zone, e.g. `Europe/Berlin`, keyboard layout
   - **Services** tab: enable SSH (password authentication)
4. Write, insert the card into the Pi. Do not switch on yet; connect the hardware first (section 3).

A network cable is more reliable than Wi-Fi for a permanently mounted terminal. Like the power cable, it enters from below through the cable opening in the bottom panel; the cable cover has its own slot for it.

Log in via SSH from the PC (after the first boot; user name as set in Raspberry Pi Imager):

```bash
ssh <user>@tapgrid.local
```

### 2.1 Server: system on the SSD

The server runs permanently and writes to the database all the time; an SSD lasts much longer than an SD card.

1. Insert the SSD into the GeeekPi M.2 adapter board and connect it to the PC with a USB adapter (or directly via the board on the Pi).
2. In the Raspberry Pi Imager choose the SSD as **Storage** and write it as described above (hostname `tapgrid`).
3. Connect the board with the U connector to a **blue USB 3 port** of the Pi, insert no SD card, switch on.

Newer Pi 4 boards boot from USB automatically without an SD card. If it does not start: boot once with an SD card and choose `sudo raspi-config` → **Advanced Options → Boot Order → USB Boot**, then restart without the card. Check that the system really runs from the SSD:

```bash
findmnt /            # expected: /dev/sda2 (SSD), not /dev/mmcblk0p2 (SD card)
```

### 2.2 Clients: unique hostname

Lite starts faster, uses less memory and, as an LCD client, also runs on a Pi Zero 2 W. Give each terminal a unique hostname, e.g. `terminal-werkstatt`; the server stays `tapgrid`.
