## 1. Überblick

Die Einrichtung dauert etwa 1–2 Stunden und läuft in dieser Reihenfolge: SD-Karte (oder SSD) beschreiben → Hardware verdrahten → System konfigurieren → tapGrid-Pakete installieren und Rolle festlegen → testen → ins Gehäuse einbauen. Alle Befehle werden auf dem Pi ausgeführt, entweder direkt im Terminalfenster oder per SSH von einem PC.

| Teil | für | Hinweis |
| --- | --- | --- |
| Raspberry Pi 4 (2 GB reicht) | Server, Client | Clients mit LCD auch Pi Zero 2 W oder Pi 3 |
| Netzteil USB-C, 5 V / 3 A (Pi 5: 5 V / 5 A) | alle | offizielles Netzteil empfohlen |
| M.2-NVMe-SSD + GeeekPi-M.2-Adapterplatine (USB 3) | Server | System und Datenbank auf SSD statt SD-Karte |
| DS3231-RTC-Modul + Knopfzelle | Server | richtige Uhrzeit auch ohne Internet |
| microSD-Karte ab 16 GB (A1/A2) | Clients | wird nach der Einrichtung schreibgeschützt |
| Waveshare 4.3inch DSI LCD (800 × 480, Touch) | Touch-Clients, optional Server | mit DSI-Flachbandkabel |
| LCD 1602 mit I²C-Adapter (PCF8574) | LCD-Clients | Adresse meist 0x27, sonst 0x3F |
| RC522 RFID-Modul 13,56 MHz | jedes Terminal | dazu MIFARE-Karten oder Schlüsselanhänger |
| LED 5 mm grün und rot, 2× 330 Ω | jedes Terminal |  |
| Aktiver Summer 5 V, BC547, 1 kΩ | jedes Terminal |  |
| Dupont-Kabel Buchse–Buchse | alle | ca. 15 je Terminal |
| M2,5-Abstandsbolzen und Schrauben | alle | Pi am Display bzw. an der Rückwand |
| 4 Schrauben M2 × 8 mm mit Muttern | Farbdisplay ST7789 | Displayplatine an der Front |
| Gehäuse (Lasercut, 2 mm Sperrholz) | Terminals | Touch-Variante oder LCD-Variante aus `gehaeuse/` |

Benötigt wird außerdem ein PC mit SD-Kartenleser bzw. USB-Anschluss für die SSD und Internetzugang am Pi (die Pakete kommen von GitHub).

**Software:** tapGrid wird als deb-Paket installiert (Kapitel 5); dabei ist egal, wie der eigene Benutzer auf dem Pi heißt. Für Windows- und Linux-PCs gibt es ebenfalls Pakete (Kapitel 10 und 15).
