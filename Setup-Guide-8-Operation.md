## 8. Operation

### 8.1 Automatic backup

Server only. In addition to the backup button in the web interface (and to mirroring, if set up), the service `tapgrid-sicherung.timer` backs up the database every night at 02:15 to `/var/lib/tapgrid/sicherung` and keeps 30 days.

```bash
sudo ls -l /var/lib/tapgrid/sicherung          # existing backups
sudo systemctl start tapgrid-sicherung         # back up now
systemctl list-timers tapgrid-sicherung        # next run
```

This backup is on the same drive as the data. At least once a week store a copy outside the Pi (backup button, NAS or USB stick). Restore: `sudo systemctl stop tapgrid-web`, copy the desired file to `/var/lib/tapgrid/tapgrid.db`, `sudo chown tapgrid:tapgrid /var/lib/tapgrid/tapgrid.db`, `sudo systemctl start tapgrid-web`.

### 8.2 Updates

Once a month outside working hours:

```bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```

New versions of tapGrid: download the new packages (5.1) and install them the same way. `config.ini`, database and certificates are kept, the services restart by themselves. On clients with write protection, switch off the overlay first (7.7).

### 8.3 Securing access

The web interface and terminals are encrypted via HTTPS (5.5); the clients check the server certificate against your own CA. Still, never open port 443 to the internet in the router; for access from outside use a VPN (e.g. FRITZ!Box VPN or WireGuard). Block a lost or stolen terminal immediately under **Terminals**.

Protect SSH access: a secure password for your own user, and if possible key-based login instead of a password.

### 8.4 Mounting in the enclosure

![Figure 3: Cutting layout of the enclosure (red = cut, blue = engrave, logo in its original grey tones)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_gehaeuse_zuschnitt.png)

1. Glue the display frame behind the front so that the visible area of the display sits centred in the window; insert the display.
2. Glue the RFID frame behind the engraved card symbol. Place the RC522 with the smooth back (without components) facing forward against the front, pin header to the right towards the radio waves; this way the antenna lies behind the card symbol. Solder the angled pin header on the component side so that no pins stick out to the front. Fix with hot glue or an adhesive pad. Position and dimensions: figure 3b and the table below.
3. Press the LEDs into the holes in the front from the inside (green on the left at “OK”, red on the right at “FEHLER”).
4. Insert sides, lid and bottom; lid and bottom have the ventilation holes.
5. Feed the power cable and, if used, the network cable from below through the opening in the bottom panel (the plugs fit through) and connect them. Slide the cable cover over it from the outside: USB cable into the narrow slot, network cable into the wide slot. Fasten the cover with two M3 screws (10 mm) and nuts on the inside; afterwards there is only room for the cables.
6. Screw the back panel to the standoffs through the slots and fit it.
7. Put two screws horizontally into the wall 80 mm apart (let the heads stick out about 3 mm), hang the enclosure on the keyholes and pull it down.

Mounting height: card symbol about 110–130 cm above the floor, not in direct sunlight and not above a radiator.

**Position of the RC522** (dimensions in mm from the outer edge of the front, front view; applies to the laser-cut enclosure and the 3D print):

![Figure 3b: Position of the RC522 in the front](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_rc522_masse.png)

| Enclosure | Front outside | Board from top | from bottom | from left/right | Centre (from left / from top) | RFID frame 70.5 × 50: from top / left |
| --- | --- | --- | --- | --- | --- | --- |
| Touch (DSI), 2 mm and 3D print | 128 × 150 | 89.2 | 21.2 | 34 | 64 / 109 | 84 / 28.8 |
| LCD, ESP32, ESP32-C3, 2 mm and 3D print | 110 × 135 | 60.2 | 35.2 | 25 | 55 / 80 | 55 / 19.8 |
| Touch (DSI), 3 mm | 130 × 152 | 90.2 | 22.2 | 35 | 65 / 110 | 85 / 29.8 |
| LCD, ESP32, ESP32-C3, 3 mm | 112 × 137 | 61.2 | 36.2 | 26 | 56 / 81 | 56 / 20.8 |
| Colour display (Pi, ESP32, C3), 2 mm and 3D print | 110 × 150 | 75.2 | 35.2 | 25 | 55 / 95 | 70 / 19.8 |
| Colour display (Pi, ESP32, C3), 3 mm | 112 × 152 | 76.2 | 36.2 | 26 | 56 / 96 | 71 / 20.8 |

The board (60 × 39.5 mm) sits horizontally and centred, with the pin header on the right (seen from the front). The antenna coil then lies on the left behind the engraved card symbol. The back of the front has a light engraving as a stop for the RFID frame. For your own enclosure: at most about 5 mm of wood or plastic between the antenna and the outside, no metal in front of it or directly behind it; at least 10 mm distance to display, Pi and cables. Print the dimensions for all variants: `python3 gehaeuse/rc522_masse.py --tabelle`.

**LCD variant** (`gehaeuse_tapgrid_lcd.svg`): screw the LCD module to the front from the inside with four M3 screws so that the black frame sits in the cut-out. The Pi is mounted horizontally on the back panel with standoffs (slots): component side facing forward, GPIO header at the top, USB-C socket at the bottom towards the cable opening, USB and network sockets on the right as seen from the front. The slots are offset so that the board then sits centred in the enclosure. RFID frame and LEDs as above.

**ST7789 colour display** (`gehaeuse_tapgrid_tft.svg` with Pi, `gehaeuse_tapgrid_esp32_tft.svg`, `gehaeuse_tapgrid_c3_tft.svg`): like the LCD or ESP32 enclosures, but 15 mm taller (110 × 150 mm). The front has a window for the visible area (29 × 33.6 mm, rounded corners).

![Figure 3c: Cutting layout with ST7789 colour display (110 × 150 × 44 mm)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_gehaeuse_tft.png)

1. Glue the display frame inside behind the front so that its opening is centred around the window (the light engraving on the inside shows the position). The display board (31.4 × 48.6 mm) is upright with the pin header at the bottom; the board starts 9 mm below the top edge (Figure 3b).
2. Place the display in the frame with the glass facing forward: the glass (30.5 × 37.6 mm, corner radius 5 mm) rests against the front inside the frame, the board rests on the back of the frame. Insert four M2 × 8 mm screws from the front through the front, the frame and the holes of the board (centre distance 24.1 × 44 mm) and tighten them hand-tight with M2 nuts at the back – not too tight, otherwise the board bends and presses on the glass. In the 3D-printed enclosure the board rests on four printed posts instead of the frame.
3. Remove the protective film first. If the picture is upside down, set `drehung = 180` in `config.ini` (ESP32: `TFT_DREHUNG 2` in `config.h`).
4. Before laser cutting, measure your own display: the values are `TFT_GLAS_W/H/R` (glass), `TFT_AKTIV_W/H` (visible area) and `TFT_LOCH_X/Y` (hole spacing of the board) in `gehaeuse/gehaeuse.py`. If the glass is not centred on the board, enter the offset in `TFT_GLAS_DY` and regenerate the files (`python3 gehaeuse.py --variante tft`).

**3 mm plywood instead of 2 mm:** use the files ending in `_3mm` (e.g. `gehaeuse_tapgrid_lcd_3mm.svg`, generated with `python3 gehaeuse.py --variante lcd --material 3`). The inner dimensions stay the same, the enclosure becomes 2 mm larger on the outside in every direction; finger joints, cut-outs and engraving adapt. The RC522 reads through 3 mm of wood just as reliably; it only has to sit directly against the inside of the front. The screws of the LCD module need to be 1 mm longer.

**3D printing instead of laser** (`gehaeuse/3d/`): the enclosure is one piece, the lid (back panel) snaps in with four latches. Dimensions, cut-outs and engraving are the same as for the laser enclosure; the display and RFID frames are printed onto the inside of the front.

![Figure 3a: 3D-printed enclosure (LCD variant), lid with snap latches](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_gehaeuse_3d.png)

- **Files:** `stl/tapgrid3d_<variante>_gehaeuse_de.stl` (English engraving: `_en`) and `stl/tapgrid3d_<variante>_deckel.stl`, variants `dsi`, `lcd`, `esp32`, `c3` plus `tft`, `esp32_tft` and `c3_tft` with colour display. To customise, use the OpenSCAD files `tapgrid3d_<variante>_<sprache>.scad`.
- **Printing:** enclosure with the front face down, lid with the outside down, both without supports. PETG works best because the latches stay springy in it; PLA works too. 0.2 mm layer height, 3 walls.
- **Coloured lettering:** the engraving is 0.6 mm deep. Start with the colour of the front, switch to the lettering colour after 0.6 mm (after the 3rd layer at 0.2 mm layer height) and back two layers later.
- **Assembly:** fit the display or LCD, RC522 and LEDs as above; fix the RC522 in the printed frame with hot glue. The Pi or ESP32 sits on the lid. Feed the cables from below through the opening in the bottom and fasten the cable cover (`stl/tapgrid3d_kabelblende.stl`) with two M3 screws and nuts, then put the lid on and press it in until all four latches click audibly into the windows in the side walls.
- **Opening:** push the four latches inwards one after the other through the windows with a small screwdriver and pull off the lid.
- **Changes:** after changing `gehaeuse/gehaeuse.py`, regenerate the files with `python3 gehaeuse/gehaeuse3d.py`; the workflow “3D-Gehäuse rendern” renders the STL files and preview images after the push.

### 8.5 Acceptance checklist

- [ ] Pi starts without intervention after a power interruption, terminal appears in full screen
- [ ] Display does not switch off even after 15 minutes without touch
- [ ] Time on the terminal is correct (`timedatectl`: synchronized yes)
- [ ] Card readable through the wood: green “CLOCK IN”, presenting it again after 60 s blue “CLOCK OUT”
- [ ] LEDs and buzzer respond
- [ ] Unknown card appears under **Cards** in the web interface
- [ ] Web interface reachable from an office PC, login as admin works
- [ ] Company, federal state, language and holidays set, all employees created and cards assigned
- [ ] Second admin account created
- [ ] Nightly backup runs (check the file in `/var/lib/tapgrid/sicherung` the next day), first copy stored outside the Pi
- [ ] Test entries deleted or test employee deactivated

Additionally for server and clients:

- [ ] Server runs from the SSD (`findmnt /` shows `/dev/sda2`)
- [ ] `sudo hwclock -r` returns the correct time; after a restart without network cable the clock is right
- [ ] Web interface only reachable via `https://`, `http://` redirects; no certificate error on the office PCs
- [ ] Every client appears as online under **Terminals**
- [ ] Unplug the network cable at the client, present a card: orange “SAVED”; plug the cable back in: the booking appears in the web interface within 30 s
- [ ] Clients: `findmnt /` shows `overlay`, `sudo tapgrid-puffer-einrichten status` shows `TGPUFFER eingehängt`
- [ ] Unplug the network cable at the client, present a card, disconnect the client from power and start it again, plug the cable back in: the entry still arrives
- [ ] Mirroring (if set up): settings show “In sync”, a new entry is visible in the external database
