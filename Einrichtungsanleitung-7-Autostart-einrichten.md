## 7. Autostart einrichten

Nach diesem Schritt startet beides nach jedem Einschalten von selbst: die Weboberfläche als Systemdienst und das Terminal, mit Touch-Display nach der automatischen Desktop-Anmeldung (7.2), mit LCD als Dienst ohne Desktop (7.4).

### 7.1 Weboberfläche als Dienst

```bash
sudo cp ~/tapgrid/systemd/tapgrid-web.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-web
systemctl status tapgrid-web        # erwartet: active (running)
```

Bei anderem Benutzernamen als `pi` vorher in der Datei `User=` und `WorkingDirectory=` anpassen. Der Dienst startet nach einem Absturz nach 3 Sekunden neu. Fehlermeldungen ansehen: `journalctl -u tapgrid-web -n 50`.

### 7.2 Terminal nach dem Login

Zuerst ein Startskript anlegen, das das Terminal nach einem Absturz neu startet:

```bash
cat > ~/tapgrid/start_terminal.sh <<'EOF'
#!/bin/sh
cd /home/pi/tapgrid
sleep 5
while true; do
  python3 -m terminal.terminal >> daten/terminal.log 2>&1
  sleep 3
done
EOF
chmod +x ~/tapgrid/start_terminal.sh
```

Dann den Autostart-Eintrag anlegen:

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/tapgrid-terminal.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=tapGrid Terminal
Exec=/home/pi/tapgrid/start_terminal.sh
EOF
sudo reboot
```

Nach dem Neustart erscheint das Terminal im Vollbild. Startet es nicht, nutzt die Installation den labwc-Autostart. Dann so einrichten (die erste Zeile übernimmt die Standardeinträge des Desktops, damit Taskleiste und Hintergrund erhalten bleiben):

```bash
mkdir -p ~/.config/labwc
[ -f ~/.config/labwc/autostart ] || cp /etc/xdg/labwc/autostart ~/.config/labwc/autostart
echo '/home/pi/tapgrid/start_terminal.sh &' >> ~/.config/labwc/autostart
```

Der Ort `~/.config/labwc/autostart` ist laut [Arch-Wiki zu labwc](https://wiki.archlinux.org/title/Labwc) der vorgesehene Platz für Programme, die mit dem Desktop starten sollen.

### 7.3 Wartung am Terminal

Wegen der Neustart-Schleife öffnet sich das Terminal nach dem Beenden (5× oben links tippen) nach 3 Sekunden wieder. Für Wartung per SSH stoppen:

```bash
pkill -f start_terminal.sh; pkill -f terminal.terminal
```

Nach der Wartung `sudo reboot` oder das Skript wieder starten. Das Protokoll des Terminals steht in `~/tapgrid/daten/terminal.log`.

### 7.4 LCD-Terminal (Client oder Server): Terminal als Dienst

```bash
sudo cp ~/tapgrid/systemd/tapgrid-terminal-lcd.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-terminal-lcd
journalctl -u tapgrid-terminal-lcd -f        # Meldungen live ansehen
```

Der Dienst startet nach einem Absturz von selbst neu und schreibt keine Protokolldateien auf die SD-Karte. Auf einem Server mit LCD genauso; dort steht in `config.ini` `modus = server` und `anzeige = lcd1602`, das Terminal bucht dann direkt in die Datenbank.

### 7.5 Server: Spiegel-Dienst (nur mit 5.7)

```bash
sudo cp ~/tapgrid/systemd/tapgrid-spiegel.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-spiegel
```

Der Zustand steht in der Weboberfläche unter **Einstellungen → Spiegelung in externe Datenbank**: grün „Synchron“ mit Rückstand 0, rot mit Fehlermeldung, wenn das Ziel nicht erreichbar ist. Spiegelung abschalten: `python3 -m zeit.spiegel --aus` und den Dienst deaktivieren.

### 7.6 Client: Offline-Puffer, der einen Stromausfall übersteht

Ist der Server oder das Netz nicht erreichbar, speichert der Client Buchungen zwischen und reicht sie nach, sobald der Server wieder antwortet. Damit diese Buchungen auch einen Stromausfall oder Neustart des Clients überstehen, obwohl die SD-Karte schreibgeschützt ist (7.7), bekommt der Client einen kleinen eigenen Speicherbereich namens `TGPUFFER` (64 MB). Nur dorthin wird geschrieben, nur während eines Ausfalls, und jede Buchung wird sofort fest gespeichert.

Zwei Möglichkeiten:

**a) Partition auf der SD-Karte (empfohlen).** Client herunterfahren, SD-Karte entnehmen und mit einem USB-Kartenleser an den Server (oder einen anderen Linux-Rechner) stecken. Die Karte muss vorher schon einmal im Client gestartet sein.

```bash
lsblk                                            # Kartenleser finden: Größe prüfen!
sudo ~/tapgrid/tools/puffer_einrichten.sh sd /dev/sdb
```

Das Skript verkleinert die Systempartition der Karte um 64 MB und legt dahinter `TGPUFFER` an; die Daten auf der Karte bleiben erhalten. Es fragt vorher nach und verändert nie den Datenträger des laufenden Systems. Achtung am Server: Dessen SSD hängt ebenfalls an USB (meist `/dev/sda`), der Kartenleser ist dann meist `/dev/sdb`.

**b) USB-Stick.** Einen kleinen USB-Stick am Client einstecken und formatieren (löscht den Stick):

```bash
lsblk
sudo ~/tapgrid/tools/puffer_einrichten.sh usb /dev/sda
```

Danach am Client (Schreibschutz noch aus) den Dienst einrichten, der den Bereich beim Start einhängt, und neu starten:

```bash
sudo cp ~/tapgrid/systemd/tapgrid-puffer.service /etc/systemd/system/
sudo cp ~/tapgrid/systemd/tapgrid-terminal-lcd.service /etc/systemd/system/    # nur LCD-Client
sudo systemctl daemon-reload
sudo systemctl enable tapgrid-puffer
sudo reboot
~/tapgrid/tools/puffer_einrichten.sh status        # erwartet: TGPUFFER eingehängt … sync … data=journal
```

Der Bereich wird bewusst nicht über `/etc/fstab` eingehängt, denn das Overlay-Dateisystem würde ihn sonst ebenfalls schreibschützen. In `config.ini` ist nichts zu ändern (`puffer = /var/lib/tgpuffer/puffer.jsonl` ist voreingestellt). Fehlt `TGPUFFER`, läuft das Terminal trotzdem und puffert nur im Arbeitsspeicher; die Statuszeile zeigt dann „Puffer nur im RAM (TGPUFFER fehlt)“.

Uhrzeit gepufferter Buchungen: Hatte der Client seit dem Start schon Kontakt zum Server, rechnet er mit dessen Uhrzeit weiter. Startet der Client während eines Ausfalls neu, ist seine Uhr nur sicher, wenn sie synchronisiert ist (4.7). Sonst merkt er sich, wie lange die Buchung zurückliegt, und datiert sie beim ersten Kontakt mit der Serverzeit. Geht auch das nicht (ein weiterer Neustart dazwischen), kommt die Buchung mit dem Hinweis „offline nachgereicht – Uhrzeit des Terminals unsicher, bitte prüfen“ an und sollte in der Monatsansicht kontrolliert werden.

### 7.7 Client: SD-Karte schreibschützen

Wenn der Client fertig eingerichtet und getestet ist, das Overlay-Dateisystem einschalten. Danach schreibt der Pi nichts mehr auf die SD-Karte außer in den Puffer-Bereich aus 7.6; alle anderen Änderungen landen im Arbeitsspeicher und sind nach einem Neustart weg. Stromausfälle können die Karte dann nicht mehr beschädigen.

```bash
sudo raspi-config     # Performance Options → Overlay File System → Ja, Boot-Partition schreibgeschützt → Ja
sudo reboot
```

Prüfen: `findmnt /` zeigt danach `overlay`, `findmnt /var/lib/tgpuffer` den Puffer-Bereich mit `rw`.

Änderungen später (Updates, neues Token, andere Serveradresse): Overlay im selben Menü ausschalten, neu starten, ändern, Overlay wieder einschalten, neu starten.
