## 7. Dienste und Autostart

Alle Teile laufen als Systemdienste unter dem Benutzer `tapgrid` und starten nach jedem Einschalten von selbst, ohne Desktop. Welche eingeschaltet sind, legt `tapgrid-rolle` fest (5.2); `tapgrid-rolle` ohne Angabe zeigt den Zustand.

| Dienst | Aufgabe |
| --- | --- |
| `tapgrid-web` + `nginx` | Weboberfläche und Schnittstelle für Terminals und Handys (Server) |
| `tapgrid-terminal` | Touch-Terminal ohne Desktop |
| `tapgrid-terminal-lcd` | LCD-1602-Terminal |
| `tapgrid-rtc` | stellt die Systemzeit beim Start aus der DS3231 |
| `tapgrid-puffer` | hängt den Offline-Puffer TGPUFFER ein (Clients, 7.6) |
| `tapgrid-sicherung.timer` | nächtliche Datensicherung (Server, 8.1) |
| `tapgrid-spiegel` | Spiegelung in eine externe Datenbank (optional, 5.7) |

Jeder Dienst startet nach einem Absturz nach 3 Sekunden neu. Zustand und Fehlermeldungen: `systemctl status <Dienst>` und `journalctl -u <Dienst> -n 50`.

### 7.1 Weboberfläche

```bash
systemctl status tapgrid-web nginx --no-pager    # erwartet: active (running)
curl -k -o /dev/null -w "%{http_code}\n" https://localhost/login     # 200 = läuft
```

`502 Bad Gateway` im Browser heißt: nginx läuft, `tapgrid-web` nicht.

### 7.2 Touch-Terminal ohne Desktop

Das Terminal zeichnet ohne Desktop direkt auf das Display: über den Grafiktreiber (Qt-Plattform `eglfs`), ohne ihn über den Bildspeicher (`linuxfb`). Es wählt das selbst. Der Dienst übernimmt die erste Textkonsole (tty1), auf dem Display erscheint also keine Anmeldung. Im Journal steht beim Start „Anzeige ohne Desktop: eglfs“.

Bleibt das Display schwarz oder bricht der Start mit „Could not open display“ ab: `sudo apt install -y libgbm1 libdrm2 libegl1` und neu starten. Hilft das nicht, mit `sudo systemctl edit tapgrid-terminal` unter `[Service]` die Zeile `Environment=QT_QPA_PLATFORM=linuxfb` ergänzen. Meldet das Terminal „Kein Bildschirm angeschlossen“, erkennt der Pi kein DSI/HDMI-Display; für ein LCD 1602 ist die Rolle `…-lcd` richtig.

### 7.3 Wartung am Terminal

5× oben links tippen beendet das Touch-Terminal; der Dienst startet es nach 3 Sekunden neu. Für Wartung per SSH anhalten und danach wieder starten:

```bash
sudo systemctl stop tapgrid-terminal          # bzw. tapgrid-terminal-lcd; Leser, LEDs und Display sind frei
sudo systemctl start tapgrid-terminal
```

Das Protokoll steht im Journal: `journalctl -u tapgrid-terminal -n 100`.

### 7.4 LCD-Terminal

Läuft auf Clients und auf einem Server mit LCD gleich (Rolle `client-lcd` bzw. `server-lcd`). Auf dem Server bucht es direkt in die Datenbank, auf Clients über HTTPS beim Server. Der Dienst schreibt keine Protokolldateien auf die SD-Karte.

```bash
journalctl -u tapgrid-terminal-lcd -f        # erwartet: „RFID-Leser bereit (RC522 v0x92)“
```

Zeigt das LCD noch eine alte Uhrzeit, schreibt kein Dienst darauf: In der `config.ini` fehlt `anzeige = lcd1602`, oder der Dienst läuft nicht.

### 7.5 Spiegel-Dienst

Einrichten und Einschalten: 5.7.

### 7.6 Client: Offline-Puffer, der einen Stromausfall übersteht

Ist der Server oder das Netz nicht erreichbar, speichert der Client Buchungen zwischen und reicht sie nach, sobald der Server wieder antwortet. Damit diese Buchungen auch einen Stromausfall oder Neustart des Clients überstehen, obwohl die SD-Karte schreibgeschützt ist (7.7), bekommt der Client einen kleinen eigenen Speicherbereich namens `TGPUFFER` (64 MB). Nur dorthin wird geschrieben, nur während eines Ausfalls, und jede Buchung wird sofort fest gespeichert.

Zwei Möglichkeiten:

**a) Partition auf der SD-Karte (empfohlen).** Client herunterfahren, SD-Karte entnehmen und mit einem USB-Kartenleser an den Server (oder einen anderen Linux-Rechner mit dem Paket `tapgrid-raspberry`) stecken. Die Karte muss vorher schon einmal im Client gestartet sein.

```bash
lsblk                                            # Kartenleser finden: Größe prüfen!
sudo tapgrid-puffer-einrichten sd /dev/sdb
```

Das Skript verkleinert die Systempartition der Karte um 64 MB und legt dahinter `TGPUFFER` an; die Daten auf der Karte bleiben erhalten. Es fragt vorher nach und verändert nie den Datenträger des laufenden Systems. Achtung am Server: Dessen SSD hängt ebenfalls an USB (meist `/dev/sda`), der Kartenleser ist dann meist `/dev/sdb`.

**b) USB-Stick.** Einen kleinen USB-Stick am Client einstecken und formatieren (löscht den Stick):

```bash
lsblk
sudo tapgrid-puffer-einrichten usb /dev/sda
```

Den Dienst `tapgrid-puffer`, der den Bereich beim Start einhängt, schaltet `tapgrid-rolle client-…` schon ein. Danach neu starten und prüfen:

```bash
sudo reboot
sudo tapgrid-puffer-einrichten status        # erwartet: TGPUFFER eingehängt … sync … data=journal
```

Der Bereich wird bewusst nicht über `/etc/fstab` eingehängt, denn das Overlay-Dateisystem würde ihn sonst ebenfalls schreibschützen. In der `config.ini` ist nichts zu ändern (`puffer = /var/lib/tgpuffer/puffer.jsonl` ist voreingestellt). Fehlt `TGPUFFER`, läuft das Terminal trotzdem und puffert nur im Arbeitsspeicher; die Statuszeile zeigt dann „Puffer nur im RAM (TGPUFFER fehlt)“.

Uhrzeit gepufferter Buchungen: Hatte der Client seit dem Start schon Kontakt zum Server, rechnet er mit dessen Uhrzeit weiter. Startet der Client während eines Ausfalls neu, ist seine Uhr nur sicher, wenn sie synchronisiert ist (4.7). Sonst merkt er sich, wie lange die Buchung zurückliegt, und datiert sie beim ersten Kontakt mit der Serverzeit. Geht auch das nicht (ein weiterer Neustart dazwischen), kommt die Buchung mit dem Hinweis „offline nachgereicht – Uhrzeit des Terminals unsicher, bitte prüfen“ an und sollte in der Monatsansicht kontrolliert werden.

### 7.7 Client: SD-Karte schreibschützen

Wenn der Client fertig eingerichtet und getestet ist, das Overlay-Dateisystem einschalten. Danach schreibt der Pi nichts mehr auf die SD-Karte außer in den Puffer-Bereich aus 7.6; alle anderen Änderungen landen im Arbeitsspeicher und sind nach einem Neustart weg. Stromausfälle können die Karte dann nicht mehr beschädigen.

```bash
sudo raspi-config     # Performance Options → Overlay File System → Ja, Boot-Partition schreibgeschützt → Ja
sudo reboot
```

Prüfen: `findmnt /` zeigt danach `overlay`, `findmnt /var/lib/tgpuffer` den Puffer-Bereich mit `rw`.

Änderungen später (Updates, neues Token, andere Serveradresse): Overlay im selben Menü ausschalten, neu starten, ändern, Overlay wieder einschalten, neu starten.
