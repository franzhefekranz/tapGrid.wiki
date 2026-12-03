## 0. Aufbau: ein Server, beliebig viele Terminals

Ein **Server** hält die einzige Datenbank, stellt die Weboberfläche per HTTPS bereit und nimmt die Buchungen aller Terminals an. Die **Client-Terminals** speichern selbst nichts: Sie buchen per HTTPS beim Server, ihre SD-Karte ist nach der Einrichtung schreibgeschützt. Optional überträgt der Server jede Änderung in Echtzeit in eine externe Datenbank.

![Bild 0: Aufbau von tapGrid](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_aufbau.png)

| Gerät | Hardware | Betriebssystem | Abschnitte |
| --- | --- | --- | --- |
| Server (Pi) | Raspberry Pi 4, M.2-SSD auf GeeekPi-Adapterplatine, DS3231-RTC; optional Touch-Display oder LCD 1602 + RC522 als eigenes Terminal | Raspberry Pi OS Lite (64-bit), von SSD; nur mit Touch-Display die Version mit Desktop | 1–5, 7, 8; Remotedesktop 4.8 |
| Server (VM) | Linux-VM in VirtualBox, kein Terminal | Debian 12 oder 13 | 10 |
| Client mit Touch | Raspberry Pi 4 (oder 3/5), 4,3"-DSI-Display, RC522, LEDs, Summer | Raspberry Pi OS (64-bit) mit Desktop | 1–4, 5.6, 6, 7.2, 7.6, 7.7 |
| Client mit LCD | Raspberry Pi Zero 2 W, 3, 4 oder 5, LCD 1602 mit I²C-Adapter, RC522, LEDs, Summer | Raspberry Pi OS Lite (64-bit) | 1–4, 5.6, 6, 7.4, 7.6, 7.7 |
| Client mit ESP32 (WLAN) | ESP32 DevKit, LCD 1602 mit I²C-Adapter, RC522, LEDs, Summer | Arduino-Firmware aus `client_esp32/` | 5.5, 12 |

Reihenfolge: zuerst den Server vollständig einrichten (inklusive HTTPS), dann je Client das Terminal in der Weboberfläche anlegen und den Client einrichten.
