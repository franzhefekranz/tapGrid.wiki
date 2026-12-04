## 0. Structure: one server, any number of terminals

A **server** holds the only database, provides the web interface via HTTPS and receives the entries of all terminals. The **client terminals** store nothing themselves: they send entries to the server via HTTPS, and their SD card is write-protected after setup. Optionally the server copies every change in real time to an external database.

![Figure 0: Structure of tapGrid](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/e_aufbau.png)

| Device | Hardware | Operating system | Sections |
| --- | --- | --- | --- |
| Server (Pi) | Raspberry Pi 4, M.2 SSD on GeeekPi adapter board, DS3231 RTC; optionally touch display or LCD 1602 + RC522 as its own terminal | Raspberry Pi OS Lite (64-bit), from SSD | 1–5, 7, 8; remote desktop 4.8 |
| Server (PC) | Windows or Linux PC that runs permanently; optionally a USB reader as its own terminal | Windows 10/11, Debian, Ubuntu | 10.1–10.3, 15 |
| Client with touch | Raspberry Pi 4 (or 3/5), 4.3" DSI display, RC522, LEDs, buzzer | Raspberry Pi OS Lite (64-bit) | 1–4, 5.6, 6, 7.2, 7.6, 7.7 |
| Client with LCD | Raspberry Pi Zero 2 W, 3, 4 or 5, LCD 1602 with I²C adapter, RC522, LEDs, buzzer | Raspberry Pi OS Lite (64-bit) | 1–4, 5.6, 6, 7.4, 7.6, 7.7 |
| Client on a PC | Windows or Linux PC with USB reader (13.56 MHz) | Windows 10/11, Debian, Ubuntu | 10.4, 10.5, 15.5 |
| Client with ESP32 (WiFi) | ESP32 DevKit, LCD 1602 with I²C adapter, RC522, LEDs, buzzer | Arduino firmware from `client_esp32/` | 5.5, 12 |

Order: first set up the server completely (including HTTPS), then create each terminal in the web interface and set up the client.
