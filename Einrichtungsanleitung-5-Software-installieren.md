## 5. Software installieren

### 5.1 Pakete

Alle benötigten Bibliotheken kommen aus den Raspberry-Pi-OS-Paketquellen, `pip` ist nicht nötig. Raspberry Pi OS Lite bringt einige Werkzeuge nicht mit, die diese Anleitung benutzt (git, unzip, i2cdetect, hwclock); die erste Zeile holt sie nach.

```bash
# Alle Pis mit Raspberry Pi OS Lite (Server und Clients)
sudo apt install -y git unzip i2c-tools util-linux-extra chrony
# Server (Pi oder Linux-PC)
sudo apt install -y python3-flask python3-openpyxl python3-reportlab python3-waitress nginx sqlite3
# Terminal mit Touch-Display (Server oder Client): Qt zeichnet ohne Desktop direkt aufs Display
sudo apt install -y python3-pyqt6 libgbm1 libdrm2 libegl1 \
                    python3-spidev python3-gpiozero python3-lgpio python3-smbus
# Terminal mit LCD 1602 (Server oder Client)
sudo apt install -y python3-spidev python3-gpiozero python3-lgpio python3-smbus
```

Auf einem Linux-PC als Server nur die Server-Zeile und `git unzip chrony`; die anderen Pakete sind für die Hardware am Pi. Einfacher geht es dort mit dem deb-Paket (10.3).

### 5.2 Projekt auf den Pi kopieren

Das Projekt liegt öffentlich auf GitHub: [github.com/franzhefekranz/tapGrid](https://github.com/franzhefekranz/tapGrid). Auf dem Pi (bzw. dem Linux-PC):

```bash
sudo apt install -y git
cd ~
git clone https://github.com/franzhefekranz/tapGrid.git tapgrid      # ergibt /home/pi/tapgrid
```

Ohne Internet am Pi: auf dem PC unter GitHub **Code → Download ZIP**, per WinSCP oder USB-Stick auf den Pi kopieren und dort nach `/home/pi/tapgrid` entpacken. Dann:

```bash
cd ~/tapgrid
mkdir -p daten
cp config.example.ini config.ini
```

### 5.3 config.ini anpassen

```bash
nano config.ini
```

| Abschnitt | Schlüssel | Wert | Bedeutung |
| --- | --- | --- | --- |
| allgemein | datenbank | `/home/pi/tapgrid/daten/tapgrid.db` | Speicherort der Daten; bei anderem Benutzernamen anpassen |
| terminal | name | z. B. `Eingang` | erscheint am Terminal und im Buchungsprotokoll |
| terminal | leser | `rc522` | `tastatur` bzw. `pcsc` für USB-Leser am PC (15.5) |
| terminal | uid\_format | `auto` | Schreibweise der Kartennummer bei USB-Lesern (15.5) |
| terminal | sperrzeit\_sekunden | `60` | gleiche Karte so lange nicht erneut buchen |
| terminal | sprache | leer | Sprache des Terminals (`de`, `en` …); leer = Standardsprache des Servers (Kapitel 11) |
| web | port | `8080` | Port der Weboberfläche |
| web | session\_minuten | `30` | automatische Abmeldung |
| hardware | rst\_gpio, summer\_gpio, led\_gruen\_gpio, led\_rot\_gpio | `25`, `18`, `23`, `24` | nur ändern, wenn anders verdrahtet |

Zusätzliche Schlüssel für Server und Clients:

| Abschnitt | Schlüssel | Server | Client |
| --- | --- | --- | --- |
| allgemein | modus | `server` | `client` |
| client | server\_url, token, ca\_datei | – | aus der Weboberfläche (5.6) |
| terminal | anzeige | `dsi`, falls der Server ein Terminal ist | `dsi` (Touch) oder `lcd1602` |
| terminal | lcd, lcd\_adresse | – | `lcd = ja` für LCD zusätzlich zum Touch-Display; Adresse aus `i2cdetect` |
| web | https | `ja` (hinter nginx) | – |
| spiegel | aktiv, typ, … | optional (5.7) | – |

Auf den Clients bleibt der Abschnitt `[allgemein] datenbank` unbenutzt: Clients haben keine Datenbank.

### 5.4 Datenbank und ersten Administrator anlegen

```bash
python3 tools/init_db.py
```

Das Skript fragt nach Benutzername (Vorgabe `admin`) und Passwort (mindestens 8 Zeichen). Mit diesem Konto meldet sich der Administrator später in der Weboberfläche an und legt dort Firma, Bundesland und die Mitarbeiter an. Den Schalter `--demo` hier **nicht** verwenden, er legt erfundene Testdaten an.

Dieser Schritt nur auf dem **Server**.

### 5.5 HTTPS einrichten (Server)

Die Weboberfläche und die Terminals verbinden sich nur verschlüsselt. Das Skript erzeugt eine eigene Zertifizierungsstelle (CA) und damit ein Zertifikat für den Server; nginx nimmt die Verbindungen an Port 443 an und leitet sie an die Anwendung weiter, die nur noch lokal lauscht.

```bash
cd ~/tapgrid
sudo sh tools/zertifikat.sh tapgrid 192.168.178.50     # Hostname und feste IP des Servers
sudo cp systemd/nginx-tapgrid.conf /etc/nginx/sites-available/tapgrid
sudo ln -sf /etc/nginx/sites-available/tapgrid /etc/nginx/sites-enabled/tapgrid
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

Das Server-Zertifikat gilt 825 Tage, die CA 10 Jahre. Zum Verlängern das Skript einfach erneut ausführen und nginx neu laden; Clients und PCs müssen nichts ändern.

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
3. Auf dem Client in `config.ini` eintragen und die CA vom Server holen:

```bash
cd ~/tapgrid
scp pi@tapgrid.local:/etc/tapgrid/tls/ca.crt ca.crt
nano config.ini
```

```bash
[allgemein]
modus = client

[client]
server_url = https://tapgrid.local
token = <Token aus der Weboberfläche>
ca_datei = /home/pi/tapgrid/ca.crt

[terminal]
name = Werkstatt
anzeige = lcd1602        # oder dsi
```

Verbindung testen (erwartet: die Antwort mit dem Terminalnamen):

```bash
curl --cacert ca.crt -H "Authorization: Bearer <Token>" https://tapgrid.local/api/v1/ping
```

### 5.7 Optional: Spiegelung in eine externe Datenbank (Server)

Der Server arbeitet weiter mit seiner lokalen Datenbank. Der Dienst `tapgrid-spiegel` überträgt jede Änderung in etwa einer Sekunde in eine externe Datenbank, zum Auswerten oder als laufende Sicherung. Änderungen werden in SQLite protokolliert, auch wenn das Ziel gerade nicht erreichbar ist, und später nachgeholt. Passwort-Hashes, Terminal-Token und der Sitzungsschlüssel werden nicht übertragen. In der externen Datenbank geänderte Werte fließen nicht zurück.

PostgreSQL vorbereiten (auf dem Datenbankserver):

```bash
sudo -u postgres psql -c "CREATE USER tapgrid_spiegel PASSWORD 'geheim';"
sudo -u postgres psql -c "CREATE DATABASE tapgrid OWNER tapgrid_spiegel;"
```

Für MariaDB entsprechend `CREATE DATABASE tapgrid; CREATE USER 'tapgrid_spiegel'@'%' IDENTIFIED BY 'geheim'; GRANT ALL ON tapgrid.* TO 'tapgrid_spiegel'@'%';`. Die Tabellen legt der Dienst selbst an.

Auf dem tapGrid-Server:

```bash
sudo apt install -y python3-psycopg2      # für MariaDB: python3-pymysql
nano ~/tapgrid/config.ini           # Abschnitt [spiegel]: aktiv = ja, typ, host, benutzer, passwort
python3 -m zeit.spiegel --voll            # Erstübertragung, zeigt die Zahl der Datensätze
python3 -m zeit.spiegel --status
```

Als Ziel geht auch eine SQLite-Datei auf einem eingehängten NAS-Laufwerk (`typ = sqlite`, `datei = /mnt/nas/tapgrid_spiegel.db`). Getestet ist die Spiegelung mit PostgreSQL 16 und SQLite; MariaDB ist umgesetzt, aber noch nicht gegen einen echten Server geprüft.
