## 5. Software installieren

tapGrid wird als deb-Paket installiert, auf dem Server genauso wie auf den Clients. `apt` holt dabei alle benötigten Bibliotheken selbst, auch die, die in Raspberry Pi OS Lite fehlen. Das Programm liegt danach unter `/usr/lib/tapgrid` und läuft als eigener Dienst-Benutzer `tapgrid`. Es spielt also keine Rolle, wie dein eigener Benutzer heißt. Wer am Programm selbst arbeiten will, installiert stattdessen aus dem Quellcode (5.8).

### 5.1 Pakete installieren

Auf jedem Pi, Server und Clients, die beiden Pakete der aktuellen Version herunterladen und installieren (Versionsnummer unter **Releases** auf GitHub):

```bash
cd ~ && V=1.1.1
wget https://github.com/franzhefekranz/tapGrid/releases/download/v$V/tapgrid_${V}_all.deb \
     https://github.com/franzhefekranz/tapGrid/releases/download/v$V/tapgrid-raspberry_${V}_all.deb
sudo apt install ./tapgrid_${V}_all.deb ./tapgrid-raspberry_${V}_all.deb
```

Das `./` vor dem Dateinamen ist wichtig, sonst sucht `apt` im Internet. Ohne Internet am Pi: die beiden Dateien am PC herunterladen und mit `scp` oder einem USB-Stick auf den Pi bringen. `tapgrid` enthält Server, Weboberfläche, Terminal-Programm und Werkzeuge; `tapgrid-raspberry` die Teile für die Hardware des Pi (RC522, LEDs, Summer, LCD, Touch-Display, Echtzeituhr, Offline-Puffer).

Nach der Installation läuft der Pi als Server: Die Ausgabe zeigt die Adresse der Weboberfläche und das erste Administrator-Passwort.

| Was | Ort |
| --- | --- |
| Programm | `/usr/lib/tapgrid` (nicht ändern, wird bei Updates ersetzt) |
| Konfiguration | `/etc/tapgrid/config.ini` (nur mit `sudo` lesbar, enthält Token und Passwörter) |
| Datenbank, erstes Passwort, Sicherungen | `/var/lib/tapgrid/` (`tapgrid.db`, `ERSTES_PASSWORT.txt`, `sicherung/`) |
| Zertifikate | `/etc/tapgrid/tls/`, Stammzertifikat zusätzlich `/etc/tapgrid/ca.crt` und `http://<Server>/ca.crt` |
| Offline-Puffer (Clients) | `/var/lib/tgpuffer` (Bereich TGPUFFER, 7.6) |
| Befehle | `tapgrid-rolle`, `tapgrid-lesertest`, `tapgrid-terminal`, `tapgrid-server`, `tapgrid-zertifikat`, `tapgrid-spiegel`, `tapgrid-puffer-einrichten` |

### 5.2 Rolle festlegen

Was der Pi tun soll, legt ein Befehl fest. Er schaltet die passenden Dienste ein und die anderen aus und trägt Modus und Anzeige in die `config.ini` ein:

| Befehl | Rolle |
| --- | --- |
| `sudo tapgrid-rolle server` | nur Server (Standard nach der Installation) |
| `sudo tapgrid-rolle server-touch` | Server und Touch-Terminal am selben Pi |
| `sudo tapgrid-rolle server-lcd` | Server und LCD-1602-Terminal am selben Pi |
| `sudo tapgrid-rolle server-tft` | Server und Farbdisplay-Terminal (ST7789) am selben Pi |
| `sudo tapgrid-rolle client-touch` | nur Touch-Terminal, bucht beim Server |
| `sudo tapgrid-rolle client-lcd` | nur LCD-Terminal, bucht beim Server |
| `sudo tapgrid-rolle client-tft` | nur Farbdisplay-Terminal (ST7789), bucht beim Server |
| `tapgrid-rolle` | zeigt Modus und eingeschaltete Dienste |

Bei den Server-Rollen sind danach Weboberfläche, nginx, die nächtliche Sicherung und die Echtzeituhr eingeschaltet, bei den Client-Rollen Terminal, Offline-Puffer und Echtzeituhr. Clients brauchen noch die Anmeldung beim Server (5.6).

### 5.3 config.ini anpassen

```bash
sudo nano /etc/tapgrid/config.ini       # speichern: Strg+O, Enter; beenden: Strg+X
```

| Abschnitt | Schlüssel | Wert | Bedeutung |
| --- | --- | --- | --- |
| terminal | name | z. B. `Eingang` | erscheint am Terminal und im Buchungsprotokoll |
| terminal | anzeige | `dsi`, `lcd1602` oder `st7789` | Touch-Display, LCD 1602 oder Farbdisplay (3.4); setzt `tapgrid-rolle` |
| terminal | lcd\_adresse | `0x27` | Adresse des LCD aus `i2cdetect -y 1` (oft `0x27` oder `0x3f`) |
| terminal | lcd | `nein` | `ja` für LCD zusätzlich zum Touch-Display |
| terminal | leser | `rc522` | `tastatur` bzw. `pcsc` für USB-Leser am PC (15.5) |
| terminal | uid\_format | `auto` | Schreibweise der Kartennummer bei USB-Lesern (15.5) |
| terminal | sperrzeit\_sekunden | `60` | gleiche Karte so lange nicht erneut buchen |
| terminal | drehung | `0` | `180` (auch 90, 270), wenn das Bild auf dem Kopf steht |
| terminal | sprache | leer | Sprache des Terminals (`de`, `en` …); leer = Standardsprache des Servers (Kapitel 11) |
| web | session\_minuten | `30` | automatische Abmeldung |
| hardware | rst\_gpio, summer\_gpio, led\_gruen\_gpio, led\_rot\_gpio | `25`, `18`, `23`, `24` | nur ändern, wenn anders verdrahtet |
| client | server\_url, token, ca\_datei | – | nur Clients, aus der Weboberfläche (5.6) |
| spiegel | aktiv, typ, … | `nein` | optional, nur Server (5.7) |

Danach den betroffenen Dienst neu starten, z. B. `sudo systemctl restart tapgrid-terminal-lcd`. `modus` (server/client) setzt `tapgrid-rolle`; die Datenbank liegt fest unter `/var/lib/tapgrid/tapgrid.db`. Kommentare am Zeilenende mit `#` oder `;` sind erlaubt.

### 5.4 Erster Administrator

Das Paket legt bei der Installation den Administrator **admin** mit einem Zufallspasswort an:

```bash
sudo cat /var/lib/tapgrid/ERSTES_PASSWORT.txt
```

Mit diesem Konto in der Weboberfläche anmelden (6.3); das Passwort muss dabei geändert werden. Danach die Datei löschen: `sudo rm /var/lib/tapgrid/ERSTES_PASSWORT.txt`. Ein vergessenes Passwort setzt `sudo -u tapgrid tapgrid-server --passwort-zuruecksetzen admin` auf ein neues Zufallspasswort zurück. Dieser Abschnitt gilt nur für den **Server**.

### 5.5 HTTPS (Server)

Die Weboberfläche und die Terminals verbinden sich nur verschlüsselt. Das Paket hat bei der Installation eine eigene Zertifizierungsstelle (CA) und damit ein Zertifikat für den Server erzeugt, ausgestellt auf den Hostnamen, `<Hostname>.local` und die IP-Adressen des Pi. nginx nimmt die Verbindungen an Port 443 an und leitet sie an die Anwendung weiter, die nur lokal lauscht; `http://` leitet auf `https://` um und liefert unter `/ca.crt` das Stammzertifikat aus.

Welche Adressen im Zertifikat stehen, und neu ausstellen (z. B. nach Wechsel der IP; die CA bleibt, Clients und PCs müssen nichts ändern):

```bash
openssl x509 -in /etc/tapgrid/tls/server.crt -noout -ext subjectAltName
sudo tapgrid-zertifikat --neu --ip 192.168.178.50 && sudo systemctl reload nginx
```

Das Server-Zertifikat gilt 825 Tage, die CA 10 Jahre.

Damit Browser keine Warnung zeigen, auf jedem Büro-PC das Stammzertifikat importieren. Es liegt unter `http://<Server>/ca.crt` (bzw. `/etc/tapgrid/tls/ca.crt`). Die Datei `ca.key` bleibt auf dem Server und wird nie weitergegeben.

| PC / Browser | So geht es |
| --- | --- |
| Windows (Edge, Chrome, meist auch Firefox) | Doppelklick auf `ca.crt` → Zertifikat installieren → Lokaler Computer → „Vertrauenswürdige Stammzertifizierungsstellen“ |
| Firefox (Windows und Linux) | Einstellungen → Datenschutz & Sicherheit → Zertifikate anzeigen → Reiter **Zertifizierungsstellen** → Importieren → Haken „Dieser CA vertrauen, um Websites zu identifizieren“ |
| Chrome/Chromium unter Linux | `chrome://certificate-manager` → Von Ihnen installiert → **Vertrauenswürdige Zertifikate** → Importieren, oder im Terminal `certutil -d sql:$HOME/.pki/nssdb -A -t "C,," -n "tapGrid CA" -i ca.crt` (Paket `libnss3-tools`) |
| Mac (Safari, Chrome) | `ca.crt` doppelklicken → Schlüsselbund **Anmeldung** → Hinzufügen; dann in der **Schlüsselbundverwaltung** „tapGrid CA“ doppelklicken → **Vertrauen** → „Bei Verwendung dieses Zertifikats: **Immer vertrauen**“ → schließen, mit Mac-Passwort bestätigen |
| iPhone / iPad (Safari) | in Safari `http://<Server>/ca.crt` öffnen → Zulassen → Einstellungen → **Profil geladen** → Installieren; danach **Einstellungen → Allgemein → Info → Zertifikatsvertrauenseinstellungen** → „tapGrid CA“ einschalten (ohne diesen Schritt bleibt die Warnung) |
| Android (Chrome) | in Chrome `http://<Server>/ca.crt` öffnen (wird heruntergeladen) → Einstellungen → Sicherheit und Datenschutz → Weitere Sicherheitseinstellungen → Verschlüsselung und Anmeldedaten → **Zertifikat installieren → CA-Zertifikat** → Datei wählen (Bezeichnungen je nach Hersteller; in den Einstellungen nach „Zertifikat“ suchen) |
| Linux systemweit (curl, Python, Terminal-Programm) | `sudo cp ca.crt /usr/local/share/ca-certificates/tapgrid-ca.crt && sudo update-ca-certificates` |

Danach den Browser ganz beenden und neu starten. Typische Stolpersteine:

- **„… nicht installiert, weil Sie den nötigen privaten Schlüssel nicht besitzen“:** Die Datei wurde unter „Ihre Zertifikate“ importiert. Sie gehört unter **Zertifizierungsstellen** bzw. **Vertrauenswürdige Zertifikate**.
- **Weiter „nicht sicher“, obwohl importiert:** Beim ersten Aufruf wurde „Risiko akzeptieren“ geklickt. Firefox merkt sich diese Ausnahme und nutzt die CA dann nicht: unter Zertifikate anzeigen → Reiter **Server** den Eintrag des Servers löschen.
- **Handy oder Mac zeigt weiter eine Warnung:** Browser bzw. Safari ganz schließen (iPhone: in der App-Übersicht nach oben wischen, Mac: ⌘Q) und die Seite neu öffnen. Auf dem iPhone ist meist der Schalter unter **Zertifikatsvertrauenseinstellungen** noch aus. Einzelheiten für Handys: 14.3.
- **Unter Linux öffnet ein Doppelklick die Datei nur im Editor:** Das ist normal, dort wird immer über den Browser bzw. die Befehle oben importiert. Firefox als Snap (Ubuntu) nutzt nur seinen eigenen Speicher.
- **Prüfen ohne Browser:** `curl --cacert ca.crt -o /dev/null -w "%{http_code}\n" https://<Server>/login` gibt `200` aus, wenn Zertifikat, CA und Adresse passen; dann liegt es nur am Browser. Die Adresse muss eine der Adressen im Zertifikat sein (`openssl x509 -in /etc/tapgrid/tls/server.crt -noout -ext subjectAltName`).

### 5.6 Client beim Server anmelden

1. Auf dem Server in der Weboberfläche als Administrator **Terminals** öffnen, Namen eingeben (z. B. „Werkstatt“), **Anlegen**.
2. Die angezeigten Zeilen (Serveradresse und Token) kopieren. Das Token erscheint nur einmal.
3. Auf dem Client die Rolle setzen, das Stammzertifikat vom Server holen und die Zeilen eintragen:

```bash
sudo tapgrid-rolle client-lcd                  # bzw. client-touch
sudo curl -o /etc/tapgrid/ca.crt http://tapgrid.local/ca.crt
sudo nano /etc/tapgrid/config.ini
```

```bash
[client]
server_url = https://tapgrid.local
token = <Token aus der Weboberfläche>
ca_datei = /etc/tapgrid/ca.crt

[terminal]
name = Werkstatt
```

`modus = client` und `anzeige` hat `tapgrid-rolle` schon eingetragen. Danach `sudo systemctl restart tapgrid-terminal-lcd` (bzw. `tapgrid-terminal`). Verbindung testen (erwartet: die Antwort mit dem Terminalnamen):

```bash
curl --cacert /etc/tapgrid/ca.crt -H "Authorization: Bearer <Token>" https://tapgrid.local/api/v1/ping
```

Statt `tapgrid.local` geht auch die feste IP des Servers; sie muss im Zertifikat stehen (5.5).

### 5.7 Optional: Spiegelung in eine externe Datenbank (Server)

Der Server arbeitet weiter mit seiner lokalen Datenbank. Der Dienst `tapgrid-spiegel` überträgt jede Änderung in etwa einer Sekunde in eine externe Datenbank, zum Auswerten oder als laufende Sicherung. Änderungen werden in SQLite protokolliert, auch wenn das Ziel gerade nicht erreichbar ist, und später nachgeholt. Passwort-Hashes, Terminal-Token, Handy-Schlüssel und der Sitzungsschlüssel werden nicht übertragen. In der externen Datenbank geänderte Werte fließen nicht zurück.

PostgreSQL vorbereiten (auf dem Datenbankserver):

```bash
sudo -u postgres psql -c "CREATE USER tapgrid_spiegel PASSWORD 'geheim';"
sudo -u postgres psql -c "CREATE DATABASE tapgrid OWNER tapgrid_spiegel;"
```

Für MariaDB entsprechend `CREATE DATABASE tapgrid; CREATE USER 'tapgrid_spiegel'@'%' IDENTIFIED BY 'geheim'; GRANT ALL ON tapgrid.* TO 'tapgrid_spiegel'@'%';`. Die Tabellen legt der Dienst selbst an.

Auf dem tapGrid-Server:

```bash
sudo apt install -y python3-psycopg2      # für MariaDB: python3-pymysql
sudo nano /etc/tapgrid/config.ini         # Abschnitt [spiegel]: aktiv = ja, typ, host, benutzer, passwort
sudo -u tapgrid tapgrid-spiegel --voll    # Erstübertragung, zeigt die Zahl der Datensätze
sudo systemctl enable --now tapgrid-spiegel
sudo -u tapgrid tapgrid-spiegel --status
```

Der Zustand steht in der Weboberfläche unter **Einstellungen → Spiegelung in externe Datenbank**: grün „Synchron“ mit Rückstand 0, rot mit Fehlermeldung, wenn das Ziel nicht erreichbar ist. Abschalten: `sudo -u tapgrid tapgrid-spiegel --aus` und `sudo systemctl disable --now tapgrid-spiegel`.

Als Ziel geht auch eine SQLite-Datei auf einem eingehängten NAS-Laufwerk (`typ = sqlite`, `datei = /mnt/nas/tapgrid_spiegel.db`; der Benutzer `tapgrid` muss dort schreiben dürfen). Getestet ist die Spiegelung mit PostgreSQL 16 und SQLite; MariaDB ist umgesetzt, aber noch nicht gegen einen echten Server geprüft.

### 5.8 Alternative: Installation aus dem Quellcode

Nur für die Arbeit am Programm selbst. Das Projekt liegt dann im eigenen Home-Ordner, und alles läuft unter dem eigenen Benutzer. Pakete aus 5.1 und Quellcode nicht gleichzeitig betreiben.

```bash
sudo apt install -y git unzip i2c-tools util-linux-extra chrony sqlite3 \
     python3-flask python3-openpyxl python3-reportlab python3-waitress python3-cryptography nginx \
     python3-pyqt6 libgbm1 libdrm2 libegl1 python3-spidev python3-gpiozero python3-lgpio python3-smbus
git clone https://github.com/franzhefekranz/tapGrid.git ~/tapgrid
cd ~/tapgrid && mkdir -p daten && cp config.example.ini config.ini
nano config.ini                            # datenbank = /home/<benutzer>/tapgrid/daten/tapgrid.db
python3 tools/init_db.py                   # fragt Benutzername und Passwort des Administrators
sudo sh tools/zertifikat.sh "$(hostname)" 192.168.178.50
sudo cp systemd/nginx-tapgrid.conf /etc/nginx/sites-available/tapgrid
sudo ln -sf /etc/nginx/sites-available/tapgrid /etc/nginx/sites-enabled/tapgrid
sudo rm -f /etc/nginx/sites-enabled/default && sudo nginx -t && sudo systemctl reload nginx
```

Die Dienstdateien in `systemd/` sind für den Benutzer `pi` geschrieben. Nach dem Kopieren die Kopien auf den eigenen Benutzer umstellen (die Dateien im Projektordner bleiben unverändert, damit `git pull` sauber durchläuft):

```bash
sudo cp systemd/tapgrid-web.service systemd/tapgrid-terminal-lcd.service /etc/systemd/system/   # nach Bedarf
sudo sed -i "s/^User=pi$/User=$USER/; s#/home/pi#$HOME#g; s/chown pi:pi/chown $USER:$USER/" /etc/systemd/system/tapgrid-*.service
sudo systemctl daemon-reload && sudo systemctl enable --now tapgrid-web tapgrid-terminal-lcd
```

Updates: `cd ~/tapgrid && git pull`, danach die Dienste neu starten. Die Befehle der folgenden Kapitel lauten dann `python3 -m zeit.rfid_mfrc522` statt `tapgrid-lesertest`, `nano ~/tapgrid/config.ini` statt `/etc/tapgrid/config.ini`, `~/tapgrid/tools/puffer_einrichten.sh` statt `tapgrid-puffer-einrichten`; die Datensicherung (8.1) per `crontab` einrichten. Umstieg auf die Pakete: 15.1.
