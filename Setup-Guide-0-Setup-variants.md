## 0. Setup variants

tapGrid always consists of exactly one **server** and any number of places where people clock in. The server holds the only database, provides the web interface via HTTPS and accepts all bookings. Clocking happens at **terminals** (Raspberry Pi, ESP32 or PC with RFID reader) or with a **phone**. Terminals store nothing themselves: they book at the server via HTTPS and only buffer while it is unreachable. Optionally the server transfers every change in real time to an external database (5.7).

Which devices to buy and which chapters to work through depends on where the server is to run and how clocking is done. The three basic variants for companies and a single-user variant for the self-employed (0.6):

![Figure 0: Setup variants A, B and C](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_varianten.png)

| | A: Pi as server | B: PC as server | C: phones only |
| --- | --- | --- | --- |
| Server | Raspberry Pi 4 with SSD and real-time clock | existing Windows or Linux PC that runs permanently | Pi as in A or PC as in B |
| Clocking at the server itself | yes, with RC522 and touch, LCD or colour display | optional with USB reader | no |
| Further terminals | Pi and ESP32 terminals | Pi, ESP32 and PC terminals | none |
| Phones | optional | optional | yes, the only way |
| Hardware effort | one Pi terminal with SSD | none, just a 13.56 MHz USB reader | none |
| Suited for | operation without an existing server, small site with a clocking point at the entrance | companies with a server or always-on PC and backups | field service, installation crews, home office, offices without a fixed entrance |

The variants can be mixed because all devices book through the same interface: a PC server can serve Pi terminals in the workshop, an ESP32 terminal in the warehouse and phones in the field at the same time. Any device can be added later without changing anything on the server.

### 0.1 Variant A: Raspberry Pi as server and terminal

A Raspberry Pi 4 is the server and usually also the first clocking point: RC522 reader and display are connected directly to the server Pi, and bookings go straight into the database without a network detour. Further entrances get Pi terminals (touch, LCD 1602 or colour display) or ESP32 terminals that book via Wi-Fi.

**Required:** Raspberry Pi 4 with M.2 SSD on GeeekPi adapter board, DS3231 real-time clock, RC522, display, LEDs, buzzer (parts list in chapter 1). For each further terminal a Pi or ESP32 with reader and display.

**Path through this guide:**

1. Server Pi: operating system on the SSD (2, 2.1), connect hardware (3), configure system with real-time clock and time server (4, 4.6).
2. Install the packages and choose role `server-touch`, `server-lcd` or `server-tft` (5.1, 5.2); just `server` if nobody clocks at the server Pi.
3. First administrator, HTTPS with fixed IP (5.4, 5.5), testing (6), check services and backup (7, 8.1).
4. Create company, employees and cards in the web interface (User Guide).
5. For each further terminal: Pi client (2–4, 5.1, 5.2 role `client-…`, 5.6, 7.6, 7.7) or ESP32 (12).
6. Optionally phones (0.4), install in enclosure (8.4), acceptance (8.5).

### 0.2 Variant B: PC as server

An existing Windows or Linux PC that runs permanently and is backed up anyway (e.g. the company server) takes over database and web interface. No Raspberry Pi is needed as server. With a USB reader (13.56 MHz, keyboard emulation or PC/SC) the server PC itself becomes a clocking point, for example at reception. Pi, ESP32 and further PC terminals book at the PC just as they would at a Pi server.

**Required:** Windows 10/11 or Debian/Ubuntu/Mint with a fixed IP address; optional USB reader (15.5). Terminals as in variant A.

**Path through this guide:**

1. Check the PC requirements: always on, fixed IP, firewall, backup (10.1).
2. Windows: installer with task “Server” (10.2, 15.3). Linux: deb package (10.3, 15.2).
3. Enable the time server on the PC if Pi terminals are added (10.2 step 6 or 10.3 step 4).
4. Optionally clock at the server PC: connect a USB reader and start tapGrid Terminal (10.2 step 8, 10.3 step 7, 15.5).
5. Create company, employees and cards in the web interface.
6. Terminals: Pi client (2–4, 5.1, 5.2, 5.6, 4.7 with the PC's IP, 7.6, 7.7), ESP32 (12) or further PCs (10.4, 10.5).
7. Optionally phones (0.4).

### 0.3 Variant C: Server without terminal, clocking only with phones

For teams without a fixed entrance – field service, installation, home office – a server without any clocking hardware is enough. Each employee clocks with their phone via the web app; bookings are stored signed on the phone and transferred as soon as it is back on the company Wi-Fi. The server stays unreachable from outside.

**Server:** a PC as in variant B (easiest if one is running anyway) or a Raspberry Pi 4 with SSD and real-time clock, without display and reader. The server's time must be correct because the phone clock is compared with it.

**Path through this guide:**

1. Set up the server: Pi with role `server` (2, 2.1, 3.5, 4, 4.6, 5.1–5.5, 7, 8.1) or PC (10.1–10.3, without USB reader and without time server).
2. Create company and employees in the web interface; cards are not needed.
3. Enable mobile clocking and fix the IP address (14.2).
4. Install the root certificate once per phone (14.3); HR creates a pairing code, the employee pairs on the company Wi-Fi (User Guide 3.7).
5. Optionally NFC stickers, e.g. in the company car (14.4).

### 0.4 Add-on for A and B: clocking with a phone

In every variant, individual employees can clock with their phone in addition or exclusively, e.g. installers alongside their colleagues at the workshop terminal. The server only needs one switch for this; setting up each phone takes a few minutes (chapter 14). Unremarkable phone bookings apply immediately and are available to HR for spot checks; conspicuous ones end up under **Validation**.

### 0.5 Clocking several times a day and assigning orders

In all variants you may clock in and out as often as you like per day. Anyone clocking with the phone can choose an order from the list when clocking in (user manual 3.7); the block until the next clock-out is credited to this order automatically. The choice is optional: time clocked without an order is assigned later in the web interface (user manual 3.8, 4.12).

### 0.6 Variant D: single user for the self-employed – phone and own notebook

For a self-employed fitter or service technician recording time for their own invoicing: clocking is done on the phone at the customer's site, one block per order. The server is the own Windows or Linux notebook; there is no company server, no terminals and no cards. The bookings reach the notebook in two ways:

- **Via Wi-Fi, automatically:** If phone and notebook are on the same network (office Wi-Fi or phone hotspot), the phone app transfers every time it is opened. If the notebook's IP address changes, the app tries all known addresses; the notebook's certificate renews itself.
- **As a file:** Without a shared network the app exports a signed file, which you bring to the notebook by mail, messenger, USB cable or cloud and import there under **Mobile clocking → Import file from phone**. Bookings imported twice are recognised.

In **single-user mode** requests, card management, terminals and the four-eyes principle for validation are dropped: the only user is administrator and employee at the same time. Mobile clocking, orders and field assignment days (no automatic break deduction) are switched on.

**Required:** Notebook with Windows 10/11 or Debian/Ubuntu/Mint, an Android phone or iPhone with a current browser.

**Path through this guide:**

1. Windows: installer with the tasks “Server” and “Single user” (10.2). Linux: install the deb package and run `sudo tapgrid-server --einrichten --einzelplatz` (10.3).
2. Create the first user, enter the company name, create yourself as an employee (user manual 5).
3. Create orders or import them as CSV (user manual 4.12).
4. Pair the phone on the shared Wi-Fi (14.3, user manual 3.7). For hotspot operation, enter the notebook address in the app if it is not found automatically.
5. Clock on the road; in the evening transfer (Wi-Fi or file) and export the order report as CSV or Excel for the invoice.

### 0.7 Devices at a glance

![Figure 0a: Setup in detail](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_aufbau.png)

| Device | Hardware | Operating system | Sections |
| --- | --- | --- | --- |
| Server (Pi) | Raspberry Pi 4, M.2 SSD on GeeekPi adapter board, DS3231 RTC; optionally touch display, LCD 1602 or colour display + RC522 as its own terminal | Raspberry Pi OS Lite (64-bit), from SSD | 1–5, 7, 8; remote desktop 4.8 |
| Server (PC) | Windows or Linux PC that runs permanently; optionally a USB reader as its own terminal | Windows 10/11, Debian, Ubuntu | 10.1–10.3, 15 |
| Client with touch | Raspberry Pi 4 (or 3/5), 4.3" DSI display, RC522, LEDs, buzzer | Raspberry Pi OS Lite (64-bit) | 1–4, 5.6, 6, 7.2, 7.6, 7.7 |
| Client with LCD or colour display | Raspberry Pi Zero 2 W, 3, 4 or 5, LCD 1602 with I²C adapter or ST7789 colour display, RC522, LEDs, buzzer | Raspberry Pi OS Lite (64-bit) | 1–4, 5.6, 6, 7.4, 7.6, 7.7 |
| Client on a PC | Windows or Linux PC with USB reader (13.56 MHz) | Windows 10/11, Debian, Ubuntu | 10.4, 10.5, 15.5 |
| Client with ESP32 (Wi-Fi) | ESP32 DevKit or C3 Super Mini, LCD 1602 with I²C adapter or ST7789 colour display, RC522, LEDs, buzzer | Arduino firmware from `client_esp32/` | 5.5, 12 |

Order: first set up the server completely (including HTTPS), then create each terminal in the web interface and set up the client.
