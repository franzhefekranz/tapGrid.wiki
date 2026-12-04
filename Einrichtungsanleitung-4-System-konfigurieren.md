## 4. System konfigurieren

Pi einschalten. Das Display bleibt beim ersten Start eventuell schwarz, bis Abschnitt 4.1 erledigt ist; die Einrichtung geht dann per SSH (oder mit HDMI-Monitor). Zuerst das System aktualisieren:

```bash
sudo apt update && sudo apt full-upgrade -y
```

### 4.1 Display-Treiber

Die Datei `/boot/firmware/config.txt` öffnen:

```bash
sudo nano /boot/firmware/config.txt
```

Am Ende unter `[all]` eintragen (die Zeile `dtoverlay=vc4-kms-v3d` steht meist schon in der Datei, dann nicht doppelt):

```bash
dtoverlay=vc4-kms-v3d
dtoverlay=vc4-kms-dsi-7inch
```

Das ist die Angabe aus dem Waveshare-Wiki für das 4,3"-DSI-Display mit 800 × 480 ([Waveshare-Wiki 43H-800480](https://waveshare.com/wiki/43H-800480-IPS)). Am Pi 5 ist DSI1 der empfohlene Anschluss; nur wenn das Display an DSI0 hängt, lautet die zweite Zeile `dtoverlay=vc4-kms-dsi-7inch,dsi0`. Speichern (Strg+O, Enter, Strg+X) und neu starten: `sudo reboot`. Touch funktioniert danach ohne weiteren Treiber.

Neuere Waveshare-Modelle mit der Bezeichnung **4.3-DSI-TOUCH-A** (480 × 800, Hochformat) brauchen einen anderen Treiber. Steht diese Bezeichnung auf deinem Display, gilt die [Anleitung für 4.3-DSI-TOUCH-A](https://docs.waveshare.com/4.3-DSI-TOUCH-A/User-Guide-Rpi) statt der beiden Zeilen oben.

### 4.2 SPI und Bildschirmschoner

```bash
sudo raspi-config nonint do_spi 0          # SPI einschalten (für den RC522)
sudo raspi-config nonint do_boot_behaviour B1   # Textkonsole, keine automatische Anmeldung
sudo raspi-config nonint do_blanking 1     # Bildschirmabschaltung aus
```

Dasselbe geht interaktiv mit `sudo raspi-config` unter **Interface Options → SPI**, **System Options → Boot / Auto Login → Console** und **Display Options → Screen Blanking → No**. Ohne die letzte Einstellung kann das Display nach etwa zehn Minuten ohne Berührung ausgehen, und Mitarbeiter sehen beim Stempeln nichts. Danach neu starten.

Prüfen, ob SPI aktiv ist:

```bash
ls /dev/spidev0.*        # erwartet: /dev/spidev0.0  /dev/spidev0.1
```

Mit LCD 1602 oder DS3231 zusätzlich I²C einschalten und die Geräte suchen:

```bash
sudo raspi-config nonint do_i2c 0
sudo apt install -y i2c-tools
i2cdetect -y 1          # erwartet: 27 (oder 3f) für das LCD, 68 für die DS3231
```

Ohne Touch-Display (LCD-Client, Server mit LCD oder ganz ohne Terminal) entfallen Bildschirmabschaltung und 4.1/4.3.

### 4.3 Bildschirm drehen (nur bei Bedarf)

Steht das Bild nach dem Einbau auf dem Kopf: in `/etc/tapgrid/config.ini` unter `[terminal]` `drehung = 180` eintragen (auch 90 oder 270) und das Terminal neu starten (`sudo systemctl restart tapgrid-terminal`). Bild und Touch werden zusammen gedreht.

### 4.4 Feste Adresse im Netzwerk

Damit die Weboberfläche immer unter derselben Adresse erreichbar ist, am einfachsten im Router (z. B. FRITZ!Box: Heimnetz → Netzwerk → Gerät → „Diesem Netzwerkgerät immer die gleiche IPv4-Adresse zuweisen“) eine feste Adresse für `tapgrid` vergeben. Alternativ direkt am Pi mit NetworkManager (Adressen an das eigene Netz anpassen):

```bash
nmcli con show                         # Namen der Verbindung ermitteln, z. B. "Wired connection 1"
sudo nmcli con mod "Wired connection 1" ipv4.method manual \
  ipv4.addresses 192.168.178.50/24 ipv4.gateway 192.168.178.1 ipv4.dns 192.168.178.1
sudo nmcli con up "Wired connection 1"
```

### 4.5 Uhrzeit

Die Buchungen sind nur so genau wie die Uhr des Pi. Mit Netzwerk stellt der Pi die Zeit automatisch über das Internet; kontrollieren mit:

```bash
timedatectl          # erwartet: Time zone: Europe/Berlin, System clock synchronized: yes
```

Ein Raspberry Pi 4 hat keine eigene Uhr mit Batterie. Startet er ohne Internet, stimmt die Zeit nicht, und alle Buchungen bis zur Synchronisation wären falsch. Deshalb bekommt der Server die DS3231 (4.6) und gibt seine Zeit an die Terminals weiter (4.7).

### 4.6 Server: DS3231 einrichten und Zeitquelle für die Terminals

In `/boot/firmware/config.txt` unter `[all]` ergänzen und neu starten:

```bash
dtoverlay=i2c-rtc,ds3231
```

Danach steht bei `i2cdetect -y 1` an Adresse 68 „UU“ (vom Treiber belegt). Die Ersatzuhr von Raspberry Pi OS entfernen und die Uhr beim Start auslesen lassen:

```bash
sudo apt install -y util-linux-extra     # enthält hwclock (fehlt in Raspberry Pi OS Lite)
sudo apt purge -y fake-hwclock
sudo hwclock -w        # aktuelle (per Internet gestellte) Zeit in die RTC schreiben
sudo hwclock -r        # prüfen
```

Den Dienst `tapgrid-rtc`, der die Systemzeit bei jedem Start aus der RTC setzt, bringt das Paket `tapgrid-raspberry` mit; `tapgrid-rolle` schaltet ihn ein (5.2).

chrony stellt die Zeit aus dem Internet, schreibt sie regelmäßig in die RTC und gibt sie an die Terminals im Netz weiter, auch wenn das Internet ausfällt. Die Vorlage kommt mit dem Paket, also nach der Installation (5.1):

```bash
sudo apt install -y chrony
sudo cp /usr/share/tapgrid-raspberry/chrony-server.conf /etc/chrony/conf.d/tapgrid.conf
sudo systemctl restart chrony
chronyc tracking       # Leap status: Normal
```

In `/etc/chrony/conf.d/tapgrid.conf` die `allow`-Zeilen auf das eigene Netz begrenzen, z. B. `allow 192.168.178.0/24`.

### 4.7 Client: Uhrzeit vom Server

Nach der Installation des Pakets (5.1):

```bash
sudo apt install -y chrony
sudo cp /usr/share/tapgrid-raspberry/chrony-client.conf /etc/chrony/conf.d/tapgrid.conf
sudo systemctl restart chrony
chronyc sources        # Zeile mit ^* zeigt auf den Server
```

In `/etc/chrony/conf.d/tapgrid.conf` steht `tapgrid.local`; bei anderem Namen oder fester IP anpassen. Live-Buchungen trägt der Server ohnehin mit seiner eigenen Uhrzeit ein; die Uhr des Clients zählt nur für Buchungen, die er während eines Netzausfalls zwischenspeichert, und für die Anzeige. Die Zeile `rtcsync` in der Datei meldet dem System, dass die Uhr gestellt ist; daran erkennt das Terminal eine sichere Uhrzeit für den Puffer (7.6).

### 4.8 Server: Remotedesktop bei Bedarf (XFCE und xrdp)

Der Server startet ohne Oberfläche; auf einem angeschlossenen Touch-Display oder LCD läuft das Terminal. Wer trotzdem einen Desktop zum Verwalten möchte (Weboberfläche im Browser auf dem Pi, Dateien, Terminalfenster), öffnet ihn nur bei Bedarf per Remotedesktop vom PC aus. Der Pi selbst zeigt dabei nichts an.

*a) Pakete installieren:* mit `--no-install-recommends`, sonst kommt der Anmeldebildschirm `lightdm` mit, der beim Start eine Oberfläche öffnen würde. `xorgxrdp` ist der Grafikteil von xrdp und muss ausdrücklich dabei sein.

```bash
sudo apt install -y --no-install-recommends xfce4 xfce4-terminal xfce4-taskmanager \
     thunar mousepad dbus-x11 xrdp xorgxrdp fonts-dejavu adwaita-icon-theme
sudo apt install -y chromium                     # Browser (optional)
```

*b) Beim Start keinen Desktop:* Der Pi bleibt im Textmodus, auch wenn später doch ein Anmeldebildschirm installiert wird.

```bash
sudo systemctl set-default multi-user.target
systemctl get-default                            # muss multi-user.target zeigen
```

*c) xrdp einrichten:* XFCE als Sitzung, Zugriff auf das Zertifikat, Dienst einschalten.

```bash
echo xfce4-session > ~/.xsession                 # für jeden Benutzer, der sich anmeldet
sudo adduser xrdp ssl-cert
sudo systemctl enable --now xrdp
systemctl status xrdp                            # active (running)
```

*d) Rückfrage „Authentifizierung erforderlich“ abstellen:* Ohne diese Regel fragt XFCE in der Remotesitzung bei jeder Anmeldung nach dem Passwort für ein „farbverwaltetes Gerät“. Datei `/etc/polkit-1/rules.d/45-xrdp-colord.rules` anlegen (`sudo nano …`):

```javascript
polkit.addRule(function(action, subject) {
    if (action.id.indexOf("org.freedesktop.color-manager.") == 0 && subject.isInGroup("sudo")) {
        return polkit.Result.YES;
    }
});
```

*e) Verbinden:* am PC mit der Remotedesktopverbindung (Windows: `mstsc`, Linux: Remmina, macOS: Windows App) zu `tapgrid` (Port 3389), Sitzung **Xorg**, Benutzer und Passwort des Pi. Abmelden über das XFCE-Menü beendet die Sitzung; nur das Fenster zu schließen lässt sie weiterlaufen.

Die Auflösung bestimmt der PC, nicht der Pi. Windows: vor dem Verbinden **Optionen einblenden → Anzeige** und die Größe wählen, mit **Speichern unter** als `.rdp`-Datei sichern; dort lassen sich auch Werte wie `desktopwidth:i:1600`, `desktopheight:i:900` und `smart sizing:i:1` (Bild passt sich der Fenstergröße an) eintragen. Remmina: im Profil **Auflösung** bzw. in der Sitzung **Dynamische Auflösungsaktualisierung**. Eine neue Auflösung gilt erst nach Abmelden über das XFCE-Menü und neuem Verbinden. Ist die Schrift zu klein: **Einstellungen → Erscheinungsbild → Schriften → DPI** erhöhen, z. B. auf 120.

Bleibt das Fenster nach der Anmeldung schwarz oder schließt sich sofort: `~/.xsession` prüfen und die Meldungen ansehen (`cat ~/.xsession-errors`, `sudo journalctl -u xrdp-sesman`). Port 3389 nur im Firmennetz freigeben, nie ins Internet.
