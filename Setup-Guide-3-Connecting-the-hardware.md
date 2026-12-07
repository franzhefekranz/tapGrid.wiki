## 3. Connecting the hardware

Only wire with the power switched off. The pin numbers are the physical numbers of the 40-pin header: pin 1 (3V3) is the corner next to the SD card slot, odd pins on the inside, even pins at the board edge.

![Figure 1: Circuit diagram with pin assignment (from `schaltplan/schaltplan_uebersicht.png`, as Fritzing file `tapgrid.fzz`)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_schaltplan.png)

The same schematic is also available as a KiCad project and PDF, see chapter 13.

### 3.1 Display

1. Insert the ribbon cable into the DSI connector of the Pi: lift the latch, push the cable in as far as it goes (contacts towards the board), press the latch down. On the Pi 5 use the DSI1 connector and the supplied 22-pin cable.
2. Screw the Pi onto the back of the display with M2.5 standoffs.
3. Power supply: according to the Waveshare wiki, the 4.3inch DSI LCD is powered via the DSI interface (about 1.2 W). If your display revision also has 5V/GND pins or pogo pins, connect them to pin 2 (5 V) and pin 6 (GND); otherwise these two wires in the diagram are omitted.

### 3.2 RFID reader RC522

| RC522 | Pi pin | Function |
| --- | --- | --- |
| 3.3V | 17 | supply – **never to 5 V** |
| RST | 22 | GPIO25 |
| GND | 20 | ground |
| IRQ | – | do not connect |
| MISO | 21 | GPIO9 (SPI MISO) |
| MOSI | 19 | GPIO10 (SPI MOSI) |
| SCK | 23 | GPIO11 (SPI SCLK) |
| SDA | 24 | GPIO8 (SPI CE0) |

Let the pin header of the RC522 point backwards (away from the front) so that the antenna lies flat behind the wood.

### 3.3 LEDs and buzzer

| Part | Wiring |
| --- | --- |
| LED green | pin 16 (GPIO23) → 330 Ω → anode (long leg); cathode (short leg, flat side) → pin 25 (GND) |
| LED red | pin 18 (GPIO24) → 330 Ω → anode; cathode → pin 30 (GND) |
| Buzzer | pin 12 (GPIO18) → 1 kΩ → base BC547; emitter → pin 14 (GND); collector → buzzer −; buzzer + → pin 4 (5 V) |

BC547 seen from the front (flat side with lettering towards you, legs down): left collector, middle base, right emitter. With a magnetic buzzer (with coil) also solder a 1N4148 diode antiparallel to the buzzer (ring towards the 5 V side); piezo buzzers do not need one.

Note: Waveshare only uses GPIO18 for PWM brightness control if the display has been modified for it. If you do that, move the buzzer to another free GPIO and change `summer_gpio` in `config.ini`.

### 3.4 Optional: LCD 1602 (I²C)

The two-line display is connected through the I²C adapter with four wires. On LCD clients it replaces the touch display, but it can also run in addition to it.

| LCD adapter | Pi pin | Function |
| --- | --- | --- |
| GND | 39 | ground |
| VCC | 4 | 5 V (shares the pin with the buzzer) |
| SDA | 3 | GPIO2 (I²C SDA) |
| SCL | 5 | GPIO3 (I²C SCL) |

The adapter pulls SDA and SCL up to 5 V with resistors; the Pi's pins are actually only rated for 3.3 V. In practice this usually works; to be safe, remove the two pull-up resistors on the adapter or use a level shifter. The blue potentiometer on the adapter sets the contrast: without adjustment the display often shows only empty or filled boxes.

**ST7789 colour display instead of LCD 1602:** Small colour displays with an ST7789 controller and SPI interface (e.g. 1.69", 240 × 280 pixels, no touch) show a large clock instead of two text lines, and a coloured screen for every booking: green clock-in, blue clock-out, yellow notice, orange “saved” (server unreachable), red error. The display shares the SPI bus with the RC522 and uses the second chip-select line.

![Figure 1d: ST7789 colour display – idle, clock-in, clock-out, already booked, unknown card, saved offline](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_st7789.png)

| Display | Pi pin | Function |
| --- | --- | --- |
| VCC | 1 | 3.3 V (not 5 V) |
| GND | 6 | Ground |
| SCL | 23 | GPIO11 (SPI SCLK, shared with RC522) |
| SDA | 19 | GPIO10 (SPI MOSI, shared with RC522) |
| CS | 26 | GPIO7 (SPI CE1; the RC522 uses CE0) |
| DC | 13 | GPIO27 |
| RES | 15 | GPIO22 |
| BLK | 33 | GPIO13 (backlight; or tied to 3.3 V) |

Set `anzeige = st7789` in `config.ini`, most easily with `sudo tapgrid-rolle server-tft` or `client-tft` (5.2). Other pins, panel size or position are under `[hardware]` (`tft_dc_gpio`, `tft_rst_gpio`, `tft_bl_gpio`, `tft_breite`, `tft_hoehe`, `tft_x_versatz`, `tft_y_versatz`); `drehung = 90` turns the display to landscape. If the picture is shifted by a few pixels or noisy at the edge, the offset is wrong: 1.69" with 240 × 280 needs `tft_y_versatz = 20`, 1.3"/1.54" with 240 × 240 usually `0`. Matching enclosures (Pi, ESP32, ESP32-C3) are described in 8.4.

### 3.5 Server: real-time clock DS3231

| DS3231 | Pi pin | Function |
| --- | --- | --- |
| VCC | 1 | 3.3 V (not 5 V) |
| GND | 9 | ground |
| SDA | 3 | GPIO2 (I²C SDA) |
| SCL | 5 | GPIO3 (I²C SCL) |

The common ZS-042 modules have a charging circuit for a rechargeable cell (LIR2032). With a normal CR2032 battery, disconnect the charging circuit (desolder the diode or the 200 Ω resistor next to the battery holder), otherwise the battery may leak. LCD and DS3231 can share the same I²C bus (addresses 0x27/0x3F and 0x68).

**Alternative DS1307** (e.g. a “Tiny RTC” module): also works, with three differences. The DS1307 needs 5 V at VCC (pin 2 or 4 instead of pin 1). The module's pull-up resistors pull SDA and SCL up to 5 V; they must be removed (R2 and R3 on the Tiny RTC), the Pi's pull-ups are sufficient. Without network the DS1307 drifts by about 1–2 minutes per month, the DS3231 by about 1 minute per year; as long as the server has internet time, chrony corrects this continuously. The Tiny RTC also has a charging circuit for an LIR2032: with a CR2032, remove diode D1. In section 4.6 then enter `dtoverlay=i2c-rtc,ds1307` instead of `ds3231`.

![Figure 1a: Cutting layout of the LCD variant (110 × 135 × 44 mm), Pi on the back panel](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_gehaeuse_lcd.png)

### 3.6 Check before switching on for the first time

- [ ] RC522 on 3.3 V (pin 17), not on 5 V
- [ ] No cable shifted (most common mistake: one row off)
- [ ] LEDs the right way round
- [ ] DSI cable the right way round and latched
