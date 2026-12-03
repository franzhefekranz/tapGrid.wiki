## 7. Autostart einrichten

Nach diesem Schritt startet beides nach jedem Einschalten von selbst: die Weboberfläche als Systemdienst und das Terminal nach der automatischen Desktop-Anmeldung.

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

### 7.4 LCD-Client: Terminal als Dienst

```bash
sudo cp ~/tapgrid/systemd/tapgrid-terminal-lcd.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-terminal-lcd
journalctl -u tapgrid-terminal-lcd -f        # Meldungen live ansehen
```

Der Dienst startet nach einem Absturz von selbst neu und schreibt keine Protokolldateien auf die SD-Karte.

### 7.5 Server: Spiegel-Dienst (nur mit 5.7)

```bash
sudo cp ~/tapgrid/systemd/tapgrid-spiegel.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tapgrid-spiegel
```

Der Zustand steht in der Weboberfläche unter **Einstellungen → Spiegelung in externe Datenbank**: grün „Synchron“ mit Rückstand 0, rot mit Fehlermeldung, wenn das Ziel nicht erreichbar ist. Spiegelung abschalten: `python3 -m zeit.spiegel --aus` und den Dienst deaktivieren.

### 7.6 Client: SD-Karte schreibschützen

Wenn der Client fertig eingerichtet und getestet ist, das Overlay-Dateisystem einschalten. Danach schreibt der Pi nichts mehr auf die SD-Karte; alle Änderungen landen im Arbeitsspeicher und sind nach einem Neustart weg. Stromausfälle können die Karte dann nicht mehr beschädigen.

```bash
sudo raspi-config     # Performance Options → Overlay File System → Ja, Boot-Partition schreibgeschützt → Ja
sudo reboot
```

Prüfen: `findmnt /` zeigt danach `overlay`. Der Offline-Puffer liegt ohnehin nur im Arbeitsspeicher (`/dev/shm`); Buchungen während eines Netzausfalls gehen also bei einem Stromausfall des Clients verloren.

Änderungen später (Updates, neues Token, andere Serveradresse): Overlay im selben Menü ausschalten, neu starten, ändern, Overlay wieder einschalten, neu starten.
