## 5. Installing the software

### 5.1 Packages

All required libraries come from the Raspberry Pi OS package sources; `pip` is not needed. Raspberry Pi OS Lite lacks some tools used in this guide (git, unzip, i2cdetect, hwclock); the first line installs them.

```bash
# All Pis with Raspberry Pi OS Lite (server and clients)
sudo apt install -y git unzip i2c-tools util-linux-extra chrony
# Server (Pi or Linux PC)
sudo apt install -y python3-flask python3-openpyxl python3-reportlab python3-waitress nginx sqlite3
# Terminal with touch display (server or client): Qt draws directly on the display without a desktop
sudo apt install -y python3-pyqt6 libgbm1 libdrm2 libegl1 \
                    python3-spidev python3-gpiozero python3-lgpio python3-smbus
# Terminal with LCD 1602 (server or client)
sudo apt install -y python3-spidev python3-gpiozero python3-lgpio python3-smbus
```

On a Linux PC as server only the server line and `git unzip chrony`; the other packages are for the hardware on the Pi. It is easier there with the deb package (10.3).

### 5.2 Copying the project to the Pi

The project is public on GitHub: [github.com/franzhefekranz/tapGrid](https://github.com/franzhefekranz/tapGrid). On the Pi (or the Linux PC):

```bash
sudo apt install -y git
cd ~
git clone https://github.com/franzhefekranz/tapGrid.git tapgrid      # results in /home/pi/tapgrid
```

Without internet on the Pi: on the PC choose **Code → Download ZIP** on GitHub, copy it to the Pi with WinSCP or a USB stick and unpack it to `/home/pi/tapgrid`. Then:

```bash
cd ~/tapgrid
mkdir -p daten
cp config.example.ini config.ini
```

### 5.3 Adapting config.ini

```bash
nano config.ini
```

| Section | Key | Value | Meaning |
| --- | --- | --- | --- |
| allgemein | datenbank | `/home/pi/tapgrid/daten/tapgrid.db` | location of the data; adapt for another username |
| terminal | name | e.g. `Eingang` | appears on the terminal and in the entry log |
| terminal | leser | `rc522` | `tastatur` or `pcsc` for USB readers on a PC (15.5) |
| terminal | uid\_format | `auto` | notation of the card number for USB readers (15.5) |
| terminal | sperrzeit\_sekunden | `60` | do not record the same card again within this time |
| terminal | sprache | empty | language of the terminal (`de`, `en` …); empty = default language of the server (chapter 11) |
| web | port | `8080` | port of the web interface |
| web | session\_minuten | `30` | automatic logout |
| hardware | rst\_gpio, summer\_gpio, led\_gruen\_gpio, led\_rot\_gpio | `25`, `18`, `23`, `24` | only change if wired differently |

Additional keys for server and clients:

| Section | Key | Server | Client |
| --- | --- | --- | --- |
| allgemein | modus | `server` | `client` |
| client | server\_url, token, ca\_datei | – | from the web interface (5.6) |
| terminal | anzeige | `dsi`, if the server is a terminal | `dsi` (touch) or `lcd1602` |
| terminal | lcd, lcd\_adresse | – | `lcd = ja` for an LCD in addition to the touch display; address from `i2cdetect` |
| web | https | `ja` (behind nginx) | – |
| spiegel | aktiv, typ, … | optional (5.7) | – |

On the clients the `[allgemein] datenbank` key stays unused: clients have no database.

### 5.4 Creating the database and the first administrator

```bash
python3 tools/init_db.py
```

The script asks for a username (default `admin`) and a password (at least 8 characters). The administrator later logs in to the web interface with this account and enters the company, federal state and employees there. Do **not** use the `--demo` switch here; it creates fictitious test data.

This step only on the **server**.

### 5.5 Setting up HTTPS (server)

The web interface and the terminals only connect encrypted. The script creates your own certificate authority (CA) and with it a certificate for the server; nginx accepts the connections on port 443 and forwards them to the application, which now only listens locally.

```bash
cd ~/tapgrid
sudo sh tools/zertifikat.sh tapgrid 192.168.178.50     # hostname and fixed IP of the server
sudo cp systemd/nginx-tapgrid.conf /etc/nginx/sites-available/tapgrid
sudo ln -sf /etc/nginx/sites-available/tapgrid /etc/nginx/sites-enabled/tapgrid
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

The server certificate is valid for 825 days, the CA for 10 years. To renew, simply run the script again and reload nginx; clients and PCs do not need to change anything.

To stop browsers from warning, import the root certificate on every office PC. It is available at `http://<server>/ca.crt` (or `/etc/tapgrid/tls/ca.crt`). The file `ca.key` stays on the server and is never passed on.

| PC / browser | How |
| --- | --- |
| Windows (Edge, Chrome, usually Firefox too) | double-click `ca.crt` → Install certificate → Local machine → “Trusted Root Certification Authorities” |
| Firefox (Windows and Linux) | Settings → Privacy & Security → View Certificates → tab **Authorities** → Import → tick “Trust this CA to identify websites” |
| Chrome/Chromium on Linux | `chrome://certificate-manager` → Installed by you → **Trusted certificates** → Import, or in a terminal `certutil -d sql:$HOME/.pki/nssdb -A -t "C,," -n "tapGrid CA" -i ca.crt` (package `libnss3-tools`) |
| Mac (Safari, Chrome) | double-click `ca.crt` → keychain **login** → Add; then in **Keychain Access** double-click “tapGrid CA” → **Trust** → “When using this certificate: **Always Trust**” → close, confirm with the Mac password |
| iPhone / iPad (Safari) | open `http://<server>/ca.crt` in Safari → Allow → Settings → **Profile Downloaded** → Install; then **Settings → General → About → Certificate Trust Settings** → switch on “tapGrid CA” (without this step the warning remains) |
| Android (Chrome) | open `http://<server>/ca.crt` in Chrome (it is downloaded) → Settings → Security and privacy → More security settings → Encryption and credentials → **Install a certificate → CA certificate** → choose the file (names vary by manufacturer; search the settings for “certificate”) |
| Linux system-wide (curl, Python, terminal program) | `sudo cp ca.crt /usr/local/share/ca-certificates/tapgrid-ca.crt && sudo update-ca-certificates` |

Then quit the browser completely and restart it. Typical pitfalls:

- **“… cannot be installed because you do not own its private key”:** the file was imported under “Your certificates”. It belongs under **Authorities** or **Trusted certificates**.
- **Still “not secure” although imported:** “Accept the risk” was clicked on the first visit. Firefox remembers this exception and then does not use the CA: under View Certificates → tab **Servers**, delete the server's entry.
- **Phone or Mac still shows a warning:** close the browser or Safari completely (iPhone: swipe it up in the app switcher, Mac: ⌘Q) and open the page again. On the iPhone the switch under **Certificate Trust Settings** is usually still off. Details for phones: 14.3.
- **On Linux a double-click only opens the file in the editor:** that is normal; there you always import via the browser or the commands above. Firefox as a snap (Ubuntu) only uses its own store.
- **Check without a browser:** `curl --cacert ca.crt -o /dev/null -w "%{http_code}\n" https://<server>/login` prints `200` if certificate, CA and address match; then only the browser is the problem. The address must be one of the addresses in the certificate (`openssl x509 -in /etc/tapgrid/tls/server.crt -noout -ext subjectAltName`).

### 5.6 Registering a client with the server

1. On the server, open **Terminals** in the web interface as administrator, enter a name (e.g. “Workshop”), **Create**.
2. Copy the lines shown (server address and token). The token is shown only once.
3. Enter them in `config.ini` on the client and fetch the CA from the server:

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
token = <token from the web interface>
ca_datei = /home/pi/tapgrid/ca.crt

[terminal]
name = Workshop
anzeige = lcd1602        # or dsi
```

Test the connection (expected: the response with the terminal name):

```bash
curl --cacert ca.crt -H "Authorization: Bearer <token>" https://tapgrid.local/api/v1/ping
```

### 5.7 Optional: mirroring to an external database (server)

The server continues to work with its local database. The `tapgrid-spiegel` service transfers every change to an external database within about one second, for analysis or as a running backup. Changes are logged in SQLite even if the target is currently unreachable and are transferred later. Password hashes, terminal tokens and the session key are not transferred. Values changed in the external database do not flow back.

Preparing PostgreSQL (on the database server):

```bash
sudo -u postgres psql -c "CREATE USER tapgrid_spiegel PASSWORD 'geheim';"
sudo -u postgres psql -c "CREATE DATABASE tapgrid OWNER tapgrid_spiegel;"
```

For MariaDB accordingly `CREATE DATABASE tapgrid; CREATE USER 'tapgrid_spiegel'@'%' IDENTIFIED BY 'geheim'; GRANT ALL ON tapgrid.* TO 'tapgrid_spiegel'@'%';`. The service creates the tables itself.

On the tapGrid server:

```bash
sudo apt install -y python3-psycopg2      # for MariaDB: python3-pymysql
nano ~/tapgrid/config.ini           # section [spiegel]: aktiv = ja, typ, host, benutzer, passwort
python3 -m zeit.spiegel --voll            # initial transfer, shows the number of records
python3 -m zeit.spiegel --status
```

An SQLite file on a mounted NAS drive also works as a target (`typ = sqlite`, `datei = /mnt/nas/tapgrid_spiegel.db`). Mirroring has been tested with PostgreSQL 16 and SQLite; MariaDB is implemented but not yet tested against a real server.
