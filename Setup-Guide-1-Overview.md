## 1. Overview

Setup takes about 1–2 hours in this order: write the SD card (or SSD) → wire the hardware → configure the system → install the software → test → set up autostart → mount in the enclosure. All commands are run on the Pi, either directly in a terminal window or via SSH from a PC.

| Part | for | Note |
| --- | --- | --- |
| Raspberry Pi 4 (2 GB is enough) | server, client | clients with LCD also Pi Zero 2 W or Pi 3 |
| USB-C power supply, 5 V / 3 A (Pi 5: 5 V / 5 A) | all | official power supply recommended |
| M.2 NVMe SSD + GeeekPi M.2 adapter board (USB 3) | server | system and database on SSD instead of SD card |
| DS3231 RTC module + coin cell | server | correct time even without internet |
| microSD card, 16 GB or more (A1/A2) | clients | write-protected after setup |
| Waveshare 4.3inch DSI LCD (800 × 480, touch) | touch clients, optionally server | with DSI ribbon cable |
| LCD 1602 with I²C adapter (PCF8574) | LCD clients | address usually 0x27, otherwise 0x3F |
| RC522 RFID module 13.56 MHz | every terminal | plus MIFARE cards or key fobs |
| LED 5 mm green and red, 2× 330 Ω | every terminal |  |
| Active buzzer 5 V, BC547, 1 kΩ | every terminal |  |
| Dupont cables female–female | all | about 15 per terminal |
| M2.5 standoffs and screws | all | Pi on the display or on the back panel |
| Enclosure (laser cut, 2 mm plywood) | terminals | touch or LCD variant from `gehaeuse/` |

You also need a PC with an SD card reader or a USB port for the SSD, and internet access on the Pi (the project comes from GitHub).

**Faster with ready-made packages:** instead of installing the software by hand as in chapter 5, there are deb packages for the Raspberry Pi and Linux PCs and a Windows installer (chapter 15). Hardware (chapter 3) and system settings (chapter 4) stay the same.
