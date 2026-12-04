## 15. Ready-made packages: Windows, Linux PC and Raspberry Pi

Instead of doing chapters 5 and 7 by hand, there are ready-made packages. They are attached to every version under **Releases** in the GitHub project (`https://github.com/franzhefekranz/tapGrid/releases`):

| File | for | contains |
| --- | --- | --- |
| `tapGrid-Setup-<version>.exe` | Windows 10/11 (64-bit) | installer: server with web interface (starts with Windows), terminal program |
| `tapGrid-portabel-<version>.zip` | Windows, no installation | the same to unzip, e.g. onto a USB stick; all data in the program folder |
| `tapgrid_<version>_all.deb` | Debian, Ubuntu, Raspberry Pi OS (PC and Pi) | server behind nginx/HTTPS, terminal program, tools |
| `tapgrid-raspberry_<version>_all.deb` | additionally on the Raspberry Pi | RC522, LEDs/buzzer, LCD 1602, touch terminal without desktop, RTC, offline buffer |

On first start, all packages create the administrator **admin** with a **random password**. The password is in the file `ERSTES_PASSWORT.txt` (location see below) and must be changed at the first login; delete the file afterwards. An update keeps database, configuration and certificates.

### 15.1 Raspberry Pi with the deb package

Beforehand as usual: install Raspberry Pi OS (Trixie or Bookworm) (chapter 2), connect the hardware (chapter 3), set up SPI/I²C, display, fixed address and time (chapter 4). Then download and install both packages:

```bash
cd ~ && V=1.0.0
wget https://github.com/franzhefekranz/tapGrid/releases/download/v$V/tapgrid_${V}_all.deb \
     https://github.com/franzhefekranz/tapGrid/releases/download/v$V/tapgrid-raspberry_${V}_all.deb
sudo apt install ./tapgrid_${V}_all.deb ./tapgrid-raspberry_${V}_all.deb
```

`apt` fetches all required packages (Flask, nginx, PyQt6, spidev …) by itself – including those missing in Raspberry Pi OS Lite. Afterwards the server is already running: the output shows the address and the first password. What else the Pi should do is set with `tapgrid-rolle`:

| Command | Role |
| --- | --- |
| `sudo tapgrid-rolle server` | server only (default after installation) |
| `sudo tapgrid-rolle server-touch` | server and touch terminal on the same Pi |
| `sudo tapgrid-rolle server-lcd` | server and LCD 1602 terminal |
| `sudo tapgrid-rolle client-touch` | touch terminal only, books on the server |
| `sudo tapgrid-rolle client-lcd` | LCD terminal only, books on the server |
| `tapgrid-rolle` | shows mode and enabled services |

For the client roles, then enter `server_url` and `token` under `[client]` in `/etc/tapgrid/config.ini` (create the terminal in the web interface, 5.6) and copy the server's root certificate to `/etc/tapgrid/ca.crt` (`scp pi@<server>:/etc/tapgrid/ca.crt /tmp/ && sudo cp /tmp/ca.crt /etc/tapgrid/`). Offline buffer and write protection as in 7.6 and 7.7; in the package the script is called `sudo tapgrid-puffer-einrichten`.

**Where is what?**

| What | Location |
| --- | --- |
| Program | `/usr/lib/tapgrid` (do not change, replaced on updates) |
| Configuration | `/etc/tapgrid/config.ini` |
| Database, first password | `/var/lib/tapgrid/` (backup: `tapgrid.db`, see 8.1) |
| Certificates | `/etc/tapgrid/tls/`, root certificate also at `/etc/tapgrid/ca.crt` and `http://<server>/ca.crt` |
| Services | `tapgrid-web`, `tapgrid-spiegel`, `tapgrid-terminal`, `tapgrid-terminal-lcd`, `tapgrid-puffer`, `tapgrid-rtc` (user `tapgrid`) |
| Commands | `tapgrid-rolle`, `tapgrid-terminal`, `tapgrid-server`, `tapgrid-zertifikat`, `tapgrid-puffer-einrichten` |

**Update:** download the new packages and install them again with `sudo apt install ./tapgrid_…deb ./tapgrid-raspberry_…deb`; the services restart by themselves. **Remove:** `sudo apt remove tapgrid-raspberry tapgrid`; the time data in `/var/lib/tapgrid` is kept even with `purge`.

**Switching from an installation according to chapter 5:** switch off the old services (`sudo systemctl disable --now tapgrid-web tapgrid-terminal tapgrid-terminal-lcd tapgrid-spiegel`, delete the unit files from `/etc/systemd/system`), install the packages, then take over the old database:

```bash
sudo systemctl stop tapgrid-web
sudo cp ~/tapgrid/daten/tapgrid.db /var/lib/tapgrid/tapgrid.db
sudo chown tapgrid:tapgrid /var/lib/tapgrid/tapgrid.db
sudo systemctl start tapgrid-web
```

The old certificates in `/etc/tapgrid/tls` remain valid; clients and phones do not need to install anything again. Transfer entries from the old `config.ini` (e.g. `[spiegel]`, `[hardware]`) to `/etc/tapgrid/config.ini`.

### 15.2 Linux PC (Debian, Ubuntu, Mint)

```bash
sudo apt install ./tapgrid_1.0.0_all.deb
```

The PC is then a server with the web interface at `https://<PC>/`. The terminal program starts from the start menu (**tapGrid Terminal**) or with `tapgrid-terminal`; it works with USB readers (15.5). If the PC should only be a terminal booking on the server: in `/etc/tapgrid/config.ini` enter `modus = client`, `server_url`, `token`, copy the root certificate to `/etc/tapgrid/ca.crt` and run `sudo systemctl disable --now tapgrid-web nginx`.

For PC/SC readers (ACR122U) also run `sudo apt install pcscd python3-pyscard`. With the ACR122U, the NFC kernel module often blocks the reader on Linux: `echo "blacklist pn533_usb" | sudo tee /etc/modprobe.d/tapgrid-acr122u.conf` and reboot.

### 15.3 Windows with the installer

Run `tapGrid-Setup-<version>.exe` (administrator rights). The tasks in the installer:

- **Server on this PC** (default): database, web interface and HTTPS on port 443. Runs as the scheduled task “tapGrid Server” at system start under the SYSTEM account – even without a logged-in user, without a window; after a crash it restarts after one minute.
- **Trust root certificate:** adds the tapGrid CA to Windows so that Edge, Chrome and Firefox do not warn on this PC.
- **Open firewall** for ports 80 and 443: needed for phones, other PCs and terminals.
- **Start terminal at logon** (off): for a clocking PC at the entrance.

At the end the installer shows the first password and opens the web interface. In the start menu under **tapGrid** you find the web interface, the terminal, **Edit configuration**, **Data folder** and the **Root certificate** (for phones and other PCs: copy the file, or open `http://<PC>/ca.crt` on the phone).

| What | Location |
| --- | --- |
| Program | `C:\Program Files\tapGrid` |
| Configuration, database, certificates, first password | `C:\ProgramData\tapGrid` (`config.ini`, `daten\tapgrid.db`, `tls\`, `ERSTES_PASSWORT.txt`) |

After changing `config.ini`, restart the server: Task Scheduler → “tapGrid Server” → End, then Run (or restart the PC). **Update:** install the new installer over the old version. **Uninstall:** Windows Settings → Apps; `C:\ProgramData\tapGrid` with the time data is kept.

If port 443 or 80 is already in use (e.g. IIS), set other ports in `config.ini` under `[server]` (e.g. `https_port = 8443`); the address is then `https://<PC>:8443/`. For phones (chapter 14) the PC needs a fixed IP; at start the server automatically issues its certificate for the current IP addresses and keeps the previous ones.

### 15.4 Windows portable

Unzip `tapGrid-portabel-<version>.zip`, e.g. to `D:\tapGrid` or onto a USB stick, and double-click **tapGrid starten.cmd**. A console window shows the address and the first password, and the browser opens. To stop: close the window. All data (`config.ini`, `daten\`, `tls\`, `ERSTES_PASSWORT.txt`) is in the unzipped folder – recognisable by the file `portabel.txt`. Intended for trying out, demonstrations or a single clocking PC; for permanent operation use the installer.

### 15.5 USB readers on a PC

On a PC (Windows or Linux) the terminal program clocks with a USB reader. The same cards as on the Pi work:

| Property | Value |
| --- | --- |
| Frequency | 13.56 MHz, ISO/IEC 14443 type A |
| Cards/tags | MIFARE Classic 1K/4K (common cards and key fobs), MIFARE Ultralight, NTAG213/215/216, DESFire, MIFARE Plus |
| What is read | only the serial number (UID, 4 or 7 bytes); nothing is written, no key needed |
| **Not** suitable | 125 kHz readers and cards (EM4100/EM4102, T5577, HID Prox) – many cheap “RFID USB readers” are 125 kHz |

Two kinds of readers, set in `config.ini` under `[terminal]`:

- **`leser = tastatur`** (default on a PC): readers that type the number like a keyboard and finish with Enter (search term “13.56 MHz USB reader keyboard emulation”). No driver needed. The terminal window must be in the foreground.
- **`leser = pcsc`**: readers with a PC/SC driver, e.g. **ACR122U**, ACR1252U, Identiv uTrust. Also works when the window is not in the foreground. With several readers, choose the right one with `pcsc_leser = ACR122` (part of the name).

**Notation of the card number:** the RC522 and PC/SC readers deliver the UID as hex, e.g. `A1B2C3D4`. Keyboard readers often type it in decimal with reversed byte order, e.g. `3569595041`. With `uid_format = auto` (default) tapGrid recognises this by itself and tries all notations when clocking – so a card enrolled on the Pi also works on the PC and vice versa. Only if a reader has an unusual output, set the format explicitly: `hex`, `hex_umgekehrt`, `dez` or `dez_umgekehrt`. When assigning a card in the web interface (card number field), the decimal number of a USB reader may be entered as well; it is converted.

**Testing:** open a text editor and hold a card to the keyboard reader – the number appears as text. In the terminal program the status line shows “Keyboard/USB reader active” or “RFID reader ready (ACS ACR122U …)”. An unknown card appears in the web interface under **Cards** and can be assigned there.

**PC as clocking station, server elsewhere:** in `config.ini` set `modus = client`, under `[client]` `server_url` and `token` (create the terminal in the web interface, 5.6), and `ca_datei` pointing to the server's root certificate. If the network fails, the terminal buffers in `puffer.jsonl` in the configuration folder and sends the entries later.

### 15.6 Troubleshooting packages

| Problem | Cause | Solution |
| --- | --- | --- |
| `apt install` reports missing dependencies | package lists outdated | `sudo apt update`, then again |
| “502 Bad Gateway” after installation | service `tapgrid-web` not running | `sudo systemctl status tapgrid-web`, `journalctl -u tapgrid-web -n 50` |
| nginx does not start, port 80 in use | other website/Apache | `sudo ss -ltnp \| grep -E ':80 \|:443 '`; switch off the other service |
| First password lost | – | `sudo cat /var/lib/tapgrid/ERSTES_PASSWORT.txt` or `C:\ProgramData\tapGrid\ERSTES_PASSWORT.txt`; already changed and forgotten: `sudo -u tapgrid tapgrid-server --passwort-zuruecksetzen admin`, or on Windows in a command prompt as administrator `"C:\Program Files\tapGrid\tapgrid-server.exe" --passwort-zuruecksetzen admin` |
| Windows: web interface not reachable | task not running or port in use | Task Scheduler → “tapGrid Server” → History; for testing, start `tapgrid-server.exe` in a command prompt – the messages show the error |
| Windows: browser still warns | certificate not trusted | Start menu → tapGrid → Root certificate → Install certificate → Local machine → “Trusted Root Certification Authorities” |
| `http://<PC>/ca.crt` reports 404 or does not load | port 80 already in use on Windows (IIS, http.sys) | load the root certificate via `https://<PC>/ca.crt` (confirm the warning once) or copy the file from the start menu |
| Keyboard reader does not clock | terminal window not in the foreground, `leser` not `tastatur` | click the window; check `config.ini` |
| Card “unknown” on the PC, known on the Pi | 125 kHz reader or unusual format | check the reader (13.56 MHz?); compare the number shown in the editor with the UID in the web interface, set `uid_format` explicitly |
| PC/SC: “No PC/SC reader found” | driver/service missing | Windows: manufacturer's driver; Linux: install `pcscd`, block `pn533_usb` for the ACR122U (15.2) |
