## 2. Installing the operating system

Which version of Raspberry Pi OS (64-bit) you need depends on the display. Only a terminal with a **touch display** needs the version **with desktop**, because the terminal interface runs on it. For a terminal with LCD 1602 and for a server without a touch display (no terminal of its own, or only an LCD), **Raspberry Pi OS Lite (64-bit)** is enough (2.2). A desktop for administration is available there on demand via remote desktop (4.8); the Pi itself starts without a graphical interface.

1. Install and start the **Raspberry Pi Imager** from raspberrypi.com on the PC.
2. **Device**: Raspberry Pi 4 (or 5). **Operating system**: Raspberry Pi OS (64-bit) or Raspberry Pi OS Lite (64-bit), see above. **Storage**: the SD card or the SSD in the USB adapter.
3. When asked about customisation, choose **Edit settings** and enter:
   - Hostname: `tapgrid` (the web interface will then be reachable at `https://tapgrid.local`)
   - Username `pi` and a secure password. Another name works too; then replace `pi` in all paths in this guide.
   - Wi-Fi (if there is no network cable), Wi-Fi country, e.g. `DE` or `GB`
   - Time zone, e.g. `Europe/Berlin`, keyboard layout
   - **Services** tab: enable SSH (password authentication)
4. Write, insert the card into the Pi. Do not switch on yet; connect the hardware first (section 3).

A network cable is more reliable than Wi-Fi for a permanently mounted terminal. The enclosure has no cut-out for it; the cable then runs through the cable passage in the back panel like the power cable.

Log in via SSH from the PC (after the first start):

```bash
ssh pi@tapgrid.local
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

### 2.2 Lite for LCD terminals and servers without touch display

For a terminal with LCD 1602 and for a server without a touch display, choose **Raspberry Pi OS Lite (64-bit)** in the Imager (under “Raspberry Pi OS (other)”). It needs no desktop, starts faster, uses less memory and, as a client, also runs on a Pi Zero 2 W. Give each terminal a unique hostname, e.g. `terminal-werkstatt`; the server stays `tapgrid`.
