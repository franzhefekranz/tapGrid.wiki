## 9. Fehlerbehebung

### Terminal und Hardware

| Problem | Prüfen / Lösung |
| --- | --- |
| Display bleibt schwarz | Zeilen in `config.txt` (4.1), DSI-Kabel richtig herum und verriegelt; beim Pi 5 DSI1 bzw. `,dsi0` |
| Display zeigt Bild, Touch geht nicht | Displaymodell prüfen (4.3-DSI-TOUCH-A braucht eigenen Treiber); Neustart |
| Display geht nach einigen Minuten aus | Bildschirmabschaltung aus (4.2), Neustart |
| Terminal startet nicht automatisch | `systemctl status tapgrid-terminal`, `journalctl -u tapgrid-terminal -n 50`; Display schwarz: Hinweise in 7.2 |
| „RFID-Leser Fehler“ am Terminal | Terminal stoppen und `sudo tapgrid-lesertest` ausführen (6.1) |
| Karte wird durch das Holz nicht gelesen | RC522 direkt an der Front-Innenseite? Metall in der Nähe? Karte flach und mittig halten |
| Summer/LEDs ohne Funktion | Polung der LEDs, BC547-Anschlüsse; im Journal (`journalctl -u tapgrid-terminal`) nach „GPIO-Rückmeldung deaktiviert“ suchen |
| Weboberfläche nicht erreichbar | `systemctl status tapgrid-web`, `journalctl -u tapgrid-web -n 50`; IP-Adresse mit `hostname -I` prüfen; `.local`-Namen funktionieren nicht in jedem Netz, dann die IP verwenden |
| Uhrzeit falsch | `timedatectl`; Internetzugang; Pi 4 ohne Internet: RTC-Modul (4.5) |
| Admin-Passwort vergessen | `sudo -u tapgrid tapgrid-server --passwort-zuruecksetzen admin` (zeigt ein neues Zufallspasswort) |

### Server, Clients und Netzwerk

| Problem | Prüfen / Lösung |
| --- | --- |
| Client: „Server NICHT erreichbar – Zertifikat ungültig“ | `ca.crt` fehlt oder stammt von einer anderen CA; Serveradresse muss zum Zertifikat passen (Name oder IP aus 5.5) |
| Client: „Terminal am Server nicht freigegeben“ | Token falsch oder Terminal gesperrt (Weboberfläche → **Terminals**) |
| Client puffert, obwohl der Server läuft | `curl`-Test aus 5.6; nginx läuft? (`systemctl status nginx`) |
| Änderungen am Client weg nach Neustart | Overlay ist an (gewollt); zum Ändern ausschalten (7.7) |
| Statuszeile „Puffer nur im RAM“ | `sudo tapgrid-puffer-einrichten status`; `systemctl status tapgrid-puffer`; Bereich anlegen (7.6) |
| Buchung mit „Uhrzeit des Terminals unsicher“ | Client war offline, wurde neu gestartet und hatte keine gestellte Uhr; Zeit prüfen und korrigieren |
| LCD bleibt leer oder zeigt alte Uhrzeit | Kontrast-Potentiometer, `i2cdetect -y 1`, `anzeige = lcd1602` und `lcd_adresse` in `/etc/tapgrid/config.ini`, `journalctl -u tapgrid-terminal-lcd` |
| `hwclock: command not found` | `sudo apt install -y util-linux-extra` |
| `hwclock: Cannot access the Hardware Clock` | Zeile `dtoverlay=i2c-rtc,ds3231` fehlt oder I²C-Verkabelung |
| Spiegelung rot in den Einstellungen | Zugangsdaten in `[spiegel]`, Firewall/Port der externen Datenbank, `journalctl -u tapgrid-spiegel -n 50` |
| Browser zeigt „502 Bad Gateway“ | nginx läuft, die Anwendung nicht: `systemctl status tapgrid-web` |

Nützliche Befehle:

```bash
hostname -I                               # IP-Adresse des Pi
vcgencmd measure_temp                     # Temperatur (im Gehäuse unter 70 °C)
vcgencmd get_throttled                    # 0x0 = Stromversorgung in Ordnung
journalctl -u tapgrid-terminal -f              # bzw. tapgrid-terminal-lcd
```

Quellen für die Display-Einrichtung: [Waveshare-Wiki 4.3inch DSI LCD](https://waveshare.com/wiki/4.3inch_DSI_LCD), [Waveshare-Wiki 43H-800480](https://waveshare.com/wiki/43H-800480-IPS).
