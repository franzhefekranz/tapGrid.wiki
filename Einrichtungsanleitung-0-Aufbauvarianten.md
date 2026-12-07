## 0. Aufbauvarianten

tapGrid besteht immer aus genau einem **Server** und beliebig vielen Stellen, an denen gestempelt wird. Der Server hält die einzige Datenbank, stellt die Weboberfläche per HTTPS bereit und nimmt alle Buchungen an. Gestempelt wird an **Terminals** (Raspberry Pi, ESP32 oder PC mit RFID-Leser) oder mit dem **Handy**. Terminals speichern selbst nichts: Sie buchen per HTTPS beim Server und puffern nur, solange er nicht erreichbar ist. Optional überträgt der Server jede Änderung in Echtzeit in eine externe Datenbank (5.7).

Welche Geräte man kauft und welche Kapitel man durcharbeitet, hängt davon ab, wo der Server laufen soll und wie gestempelt wird. Die drei Grundvarianten für Firmen und eine Einzelplatz-Variante für Selbstständige (0.6):

![Bild 0: Aufbauvarianten A, B und C](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_varianten.png)

| | A: Pi als Server | B: PC als Server | C: nur Handys |
| --- | --- | --- | --- |
| Server | Raspberry Pi 4 mit SSD und Echtzeituhr | vorhandener Windows- oder Linux-PC, der dauernd läuft | Pi wie in A oder PC wie in B |
| Stempeln am Server selbst | ja, mit RC522 und Touch-, LCD- oder Farbdisplay | optional mit USB-Leser | nein |
| weitere Terminals | Pi- und ESP32-Terminals | Pi-, ESP32- und PC-Terminals | keine |
| Handys | optional | optional | ja, einziger Weg |
| Hardware-Aufwand | ein Pi-Terminal mit SSD | keiner, nur USB-Leser 13,56 MHz | keiner |
| geeignet für | Betrieb ohne vorhandenen Server, kleiner Standort mit Stempelstelle am Eingang | Firmen mit Server oder Dauer-PC und Datensicherung | Außendienst, Montage, Homeoffice, Büros ohne festen Eingang |

Die Varianten lassen sich mischen, weil alle Geräte über dieselbe Schnittstelle buchen: Ein PC-Server kann gleichzeitig Pi-Terminals in der Halle, ein ESP32-Terminal im Lager und Handys im Außendienst bedienen. Später dazukommen kann jedes Gerät, ohne am Server etwas umzubauen.

### 0.1 Variante A: Raspberry Pi als Server und Terminal

Ein Raspberry Pi 4 ist Server und meist zugleich die erste Stempelstelle: RC522-Leser und Display hängen direkt am Server-Pi, gebucht wird ohne Netzwerkumweg in die Datenbank. Weitere Eingänge bekommen Pi-Terminals (Touch, LCD 1602 oder Farbdisplay) oder ESP32-Terminals, die per WLAN buchen.

**Benötigt:** Raspberry Pi 4 mit M.2-SSD auf GeeekPi-Adapterplatine, DS3231-Echtzeituhr, RC522, Display, LEDs, Summer (Teileliste in Kapitel 1). Je weiterem Terminal ein Pi oder ESP32 mit Leser und Display.

**Weg durch die Anleitung:**

1. Server-Pi: Betriebssystem auf die SSD (2, 2.1), Hardware anschließen (3), System konfigurieren mit Echtzeituhr und Zeitserver (4, 4.6).
2. Pakete installieren und Rolle `server-touch`, `server-lcd` oder `server-tft` wählen (5.1, 5.2); nur `server`, wenn am Server-Pi nicht gestempelt wird.
3. Erster Administrator, HTTPS mit fester IP (5.4, 5.5), testen (6), Dienste und Sicherung prüfen (7, 8.1).
4. In der Weboberfläche Firma, Mitarbeiter und Karten anlegen (Bedienungsanleitung).
5. Je weiterem Terminal: Pi-Client (2–4, 5.1, 5.2 Rolle `client-…`, 5.6, 7.6, 7.7) oder ESP32 (12).
6. Optional Handys (0.4), Gehäuse einbauen (8.4), Abnahme (8.5).

### 0.2 Variante B: PC als Server

Ein vorhandener Windows- oder Linux-PC, der ohnehin dauernd läuft und gesichert wird (z. B. der Firmenserver), übernimmt Datenbank und Weboberfläche. Ein Raspberry Pi als Server entfällt. Mit einem USB-Leser (13,56 MHz, Tastatur-Emulation oder PC/SC) wird der Server-PC selbst zur Stempelstelle, etwa am Empfang. Pi-, ESP32- und weitere PC-Terminals buchen genauso beim PC wie bei einem Pi-Server.

**Benötigt:** Windows 10/11 oder Debian/Ubuntu/Mint mit fester IP-Adresse; optional USB-Leser (15.5). Terminals wie in Variante A.

**Weg durch die Anleitung:**

1. Anforderungen an den PC prüfen: läuft immer, feste IP, Firewall, Datensicherung (10.1).
2. Windows: Installer mit Aufgabe „Server“ (10.2, 15.3). Linux: deb-Paket (10.3, 15.2).
3. Zeitserver auf dem PC einschalten, wenn Pi-Terminals dazukommen (10.2 Schritt 6 bzw. 10.3 Schritt 4).
4. Optional am Server-PC stempeln: USB-Leser anschließen und tapGrid Terminal starten (10.2 Schritt 8, 10.3 Schritt 7, 15.5).
5. In der Weboberfläche Firma, Mitarbeiter und Karten anlegen.
6. Terminals: Pi-Client (2–4, 5.1, 5.2, 5.6, 4.7 mit der IP des PCs, 7.6, 7.7), ESP32 (12) oder weitere PCs (10.4, 10.5).
7. Optional Handys (0.4).

### 0.3 Variante C: Server ohne Terminal, gestempelt wird nur mit dem Handy

Für Teams ohne festen Eingang – Außendienst, Montage, Homeoffice – reicht ein Server ohne jede Stempelhardware. Jeder Mitarbeiter stempelt mit seinem Handy über die Web-App; die Buchungen werden auf dem Handy signiert gespeichert und übertragen, sobald es wieder im Firmen-WLAN ist. Der Server bleibt von außen unerreichbar.

**Server:** ein PC wie in Variante B (am einfachsten, wenn einer läuft) oder ein Raspberry Pi 4 mit SSD und Echtzeituhr ohne Display und Leser. Die Uhrzeit des Servers muss stimmen, weil die Handyuhr mit ihr verglichen wird.

**Weg durch die Anleitung:**

1. Server einrichten: Pi mit Rolle `server` (2, 2.1, 3.5, 4, 4.6, 5.1–5.5, 7, 8.1) oder PC (10.1–10.3, ohne USB-Leser und ohne Zeitserver).
2. Firma und Mitarbeiter in der Weboberfläche anlegen; Karten sind nicht nötig.
3. Mobil stempeln einschalten und die feste IP-Adresse festlegen (14.2).
4. Je Handy einmal das Stammzertifikat installieren (14.3), HR erzeugt einen Kopplungscode, der Mitarbeiter koppelt im Firmen-WLAN (Bedienungsanleitung 3.7).
5. Optional NFC-Aufkleber, z. B. im Firmenwagen (14.4).

### 0.4 Zusatz zu A und B: mit dem Handy stempeln

In jeder Variante können einzelne Mitarbeiter zusätzlich oder ausschließlich mit dem Handy stempeln, z. B. Monteure neben den Kollegen am Terminal in der Halle. Am Server ist dafür nur ein Schalter nötig; die Einrichtung je Handy dauert wenige Minuten (Kapitel 14). Unauffällige Handy-Buchungen gelten sofort und stehen bei HR zur Stichprobe, auffällige landen unter **Validierung**.

### 0.5 Mehrmals am Tag stempeln und Aufträge zuordnen

In allen Varianten darf man beliebig oft am Tag kommen und gehen. Wer mit dem Handy stempelt, kann beim Kommen einen Auftrag aus der Liste wählen (Bedienungsanleitung 3.7); der Block bis zum nächsten Gehen wird diesem Auftrag automatisch gutgeschrieben. Die Auswahl ist freiwillig: Ohne Auftrag gestempelte Zeit wird später in der Weboberfläche zugeordnet (Bedienungsanleitung 3.8, 4.12).

### 0.6 Variante D: Einzelplatz für Selbstständige – Handy und eigenes Notebook

Für einen selbstständigen Monteur oder Servicetechniker, der seine Zeit für die eigene Abrechnung erfasst: Gestempelt wird mit dem Handy beim Kunden, je Auftrag ein Block. Server ist das eigene Windows- oder Linux-Notebook; einen Firmenserver, Terminals oder Karten gibt es nicht. Die Buchungen gelangen auf zwei Wegen aufs Notebook:

- **Per WLAN, automatisch:** Sind Handy und Notebook im selben Netz (Büro-WLAN oder Handy-Hotspot), überträgt die Handy-App bei jedem Öffnen. Wechselt die IP-Adresse des Notebooks, versucht die App alle bekannten Adressen; das Zertifikat des Notebooks erneuert sich dabei selbst.
- **Als Datei:** Ohne gemeinsames Netz exportiert die App eine signierte Datei, die man per Mail, Messenger, USB-Kabel oder Cloud aufs Notebook bringt und dort unter **Mobil stempeln → Datei vom Handy importieren** importiert. Doppelt eingelesene Buchungen werden erkannt.

Im **Einzelplatzmodus** entfallen Anträge, Kartenverwaltung, Terminals und das Vier-Augen-Prinzip bei der Validierung: Der einzige Benutzer ist Administrator und Mitarbeiter zugleich. Mobil stempeln, Aufträge und Montagetage (ohne automatischen Pausenabzug) sind eingeschaltet.

**Benötigt:** Notebook mit Windows 10/11 oder Debian/Ubuntu/Mint, ein Android- oder iPhone-Handy mit aktuellem Browser.

**Weg durch die Anleitung:**

1. Windows: Installer mit den Aufgaben „Server“ und „Einzelplatz“ (10.2). Linux: deb-Paket installieren und `sudo tapgrid-server --einrichten --einzelplatz` (10.3).
2. Ersten Benutzer anlegen, Firmenname eintragen, sich selbst als Mitarbeiter anlegen (Bedienungsanleitung 5).
3. Aufträge anlegen oder als CSV importieren (Bedienungsanleitung 4.12).
4. Handy im gemeinsamen WLAN koppeln (14.3, Bedienungsanleitung 3.7). Für den Hotspot-Betrieb die Notebook-Adresse in der App eintragen, falls sie nicht automatisch gefunden wird.
5. Unterwegs stempeln; abends übertragen (WLAN oder Datei) und die Auftragsauswertung als CSV oder Excel für die Rechnung exportieren.

### 0.7 Geräte im Überblick

![Bild 0a: Aufbau im Detail](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/e_aufbau.png)

| Gerät | Hardware | Betriebssystem | Abschnitte |
| --- | --- | --- | --- |
| Server (Pi) | Raspberry Pi 4, M.2-SSD auf GeeekPi-Adapterplatine, DS3231-RTC; optional Touch-Display, LCD 1602 oder Farbdisplay + RC522 als eigenes Terminal | Raspberry Pi OS Lite (64-bit), von SSD | 1–5, 7, 8; Remotedesktop 4.8 |
| Server (PC) | Windows- oder Linux-PC, der dauernd läuft; optional USB-Leser als eigenes Terminal | Windows 10/11, Debian, Ubuntu | 10.1–10.3, 15 |
| Client mit Touch | Raspberry Pi 4 (oder 3/5), 4,3"-DSI-Display, RC522, LEDs, Summer | Raspberry Pi OS Lite (64-bit) | 1–4, 5.6, 6, 7.2, 7.6, 7.7 |
| Client mit LCD oder Farbdisplay | Raspberry Pi Zero 2 W, 3, 4 oder 5, LCD 1602 mit I²C-Adapter oder Farbdisplay ST7789, RC522, LEDs, Summer | Raspberry Pi OS Lite (64-bit) | 1–4, 5.6, 6, 7.4, 7.6, 7.7 |
| Client am PC | Windows- oder Linux-PC mit USB-Leser (13,56 MHz) | Windows 10/11, Debian, Ubuntu | 10.4, 10.5, 15.5 |
| Client mit ESP32 (WLAN) | ESP32 DevKit oder C3 Super Mini, LCD 1602 mit I²C-Adapter oder Farbdisplay ST7789, RC522, LEDs, Summer | Arduino-Firmware aus `client_esp32/` | 5.5, 12 |

Reihenfolge: zuerst den Server vollständig einrichten (inklusive HTTPS), dann je Client das Terminal in der Weboberfläche anlegen und den Client einrichten.
