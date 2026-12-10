## 5. Installing the software

tapGrid is installed as a deb package, on the server just like on the clients. `apt` fetches all required libraries by itself, including those missing in Raspberry Pi OS Lite. The program is then located in `/usr/lib/tapgrid` and runs as its own service user `tapgrid`. So it does not matter what your own user is called. Anyone who wants to work on the program itself installs from source instead (5.8).

### 5.1 Installing the packages

On every Pi, server and clients, download and install the two packages of the current version (version number under **Releases** on GitHub):

```bash
cd ~ && V=1.1.1
wget https://github.com/franzhefekranz/tapGrid/releases/download/v$V/tapgrid_${V}_all.deb \
     https://github.com/franzhefekranz/tapGrid/releases/download/v$V/tapgrid-raspberry_${V}_all.deb
sudo apt install ./tapgrid_${V}_all.deb ./tapgrid-raspberry_${V}_all.deb
```

The `./` before the file name is important, otherwise `apt` searches the internet. Without internet on the Pi: download the two files on the PC and bring them to the Pi with `scp` or a USB stick. `tapgrid` contains server, web interface, terminal program and tools; `tapgrid-raspberry` the parts for the Pi's hardware (RC522, LEDs, buzzer, LCD, touch display, real-time clock, offline buffer).

After installation the Pi runs as a server: the output shows the address of the web interface and the first administrator password.

| What | Location |
| --- | --- |
| Program | `/usr/lib/tapgrid` (do not change, replaced on updates) |
| Configuration | `/etc/tapgrid/config.ini` (readable only with `sudo`, contains tokens and passwords) |
| Database, first password, backups | `/var/lib/tapgrid/` (`tapgrid.db`, `ERSTES_PASSWORT.txt`, `sicherung/`) |
| Certificates | `/etc/tapgrid/tls/`, root certificate also at `/etc/tapgrid/ca.crt` and `http://<server>/ca.crt` |
| Offline buffer (clients) | `/var/lib/tgpuffer` (area TGPUFFER, 7.6) |
| Commands | `tapgrid-rolle`, `tapgrid-lesertest`, `tapgrid-terminal`, `tapgrid-server`, `tapgrid-zertifikat`, `tapgrid-spiegel`, `tapgrid-puffer-einrichten` |

### 5.2 Setting the role

One command determines what the Pi does. It switches on the matching services and the others off, and enters mode and display in `config.ini`:

| Command | Role |
| --- | --- |
| `sudo tapgrid-rolle server` | server only (default after installation) |
| `sudo tapgrid-rolle server-touch` | server and touch terminal on the same Pi |
| `sudo tapgrid-rolle server-lcd` | server and LCD 1602 terminal on the same Pi |
| `sudo tapgrid-rolle server-tft` | Server and colour display terminal (ST7789) on the same Pi |
| `sudo tapgrid-rolle client-touch` | touch terminal only, books on the server |
| `sudo tapgrid-rolle client-lcd` | LCD terminal only, books on the server |
| `sudo tapgrid-rolle client-tft` | Colour display terminal (ST7789) only, books at the server |
| `tapgrid-rolle` | shows mode and enabled services |

With the server roles, web interface, nginx, the nightly backup and the real-time clock are switched on; with the client roles, terminal, offline buffer and real-time clock. Clients still need to be registered with the server (5.6).

### 5.3 Adapting config.ini

```bash
sudo nano /etc/tapgrid/config.ini       # save: Ctrl+O, Enter; exit: Ctrl+X
```

| Section | Key | Value | Meaning |
| --- | --- | --- | --- |
| terminal | name | e.g. `Eingang` | appears on the terminal and in the entry log |
| terminal | anzeige | `dsi`, `lcd1602` or `st7789` | Touch display, LCD 1602 or colour display (3.4); set by `tapgrid-rolle` |
| terminal | lcd\_adresse | `0x27` | address of the LCD from `i2cdetect -y 1` (often `0x27` or `0x3f`) |
| terminal | lcd | `nein` | `ja` for an LCD in addition to the touch display |
| terminal | leser | `rc522` | `tastatur` or `pcsc` for USB readers on a PC (15.5) |
| terminal | uid\_format | `auto` | notation of the card number for USB readers (15.5) |
| terminal | sperrzeit\_sekunden | `60` | do not record the same card again within this time |
| terminal | drehung | `0` | `180` (also 90, 270) if the picture is upside down |
| terminal | sprache | empty | language of the terminal (`de`, `en` …); empty = default language of the server (chapter 11) |
| web | session\_minuten | `30` | automatic logout |
| hardware | rst\_gpio, summer\_gpio, led\_gruen\_gpio, led\_rot\_gpio | `25`, `18`, `23`, `24` | only change if wired differently |
| client | server\_url, token, ca\_datei | – | clients only, from the web interface (5.6) |
| spiegel | aktiv, typ, … | `nein` | optional, server only (5.7) |

Then restart the affected service, e.g. `sudo systemctl restart tapgrid-terminal-lcd`. `modus` (server/client) is set by `tapgrid-rolle`; the database is always at `/var/lib/tapgrid/tapgrid.db`. Comments at the end of a line with `#` or `;` are allowed.

### 5.4 First administrator

During installation the package creates the administrator **admin** with a random password:

```bash
sudo cat /var/lib/tapgrid/ERSTES_PASSWORT.txt
```

Log in to the web interface with this account (6.3); the password must be changed in the process. Then delete the file: `sudo rm /var/lib/tapgrid/ERSTES_PASSWORT.txt`. A forgotten password is reset to a new random password with `sudo -u tapgrid tapgrid-server --passwort-zuruecksetzen admin`. This section applies to the **server** only.

### 5.5 HTTPS (server)

The web interface and the terminals only connect encrypted. During installation the package created its own certificate authority (CA) and with it a certificate for the server, issued for the host name, `<hostname>.local` and the Pi's IP addresses. nginx accepts the connections on port 443 and forwards them to the application, which only listens locally; `http://` redirects to `https://` and serves the root certificate at `/ca.crt`.

Which addresses are in the certificate, and re-issuing it (e.g. after an IP change; the CA stays, clients and PCs need not change anything):

```bash
openssl x509 -in /etc/tapgrid/tls/server.crt -noout -ext subjectAltName
sudo tapgrid-zertifikat --neu --ip 192.168.178.50 && sudo systemctl reload nginx
```

The server certificate is valid for 825 days, the CA for 10 years.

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
3. On the client, set the role, get the root certificate from the server and enter the lines:

```bash
sudo tapgrid-rolle client-lcd                  # or client-touch
sudo curl -o /etc/tapgrid/ca.crt http://tapgrid.local/ca.crt
sudo nano /etc/tapgrid/config.ini
```

```bash
[client]
server_url = https://tapgrid.local
token = <token from the web interface>
ca_datei = /etc/tapgrid/ca.crt

[terminal]
name = Workshop
```

`tapgrid-rolle` has already entered `modus = client` and `anzeige`. Then run `sudo systemctl restart tapgrid-terminal-lcd` (or `tapgrid-terminal`). Test the connection (expected: the response with the terminal name):

```bash
curl --cacert /etc/tapgrid/ca.crt -H "Authorization: Bearer <token>" https://tapgrid.local/api/v1/ping
```

Instead of `tapgrid.local` the server's fixed IP also works; it must be in the certificate (5.5).

### 5.7 Optional: mirroring to an external database (server)

The server keeps working with its local database. The service `tapgrid-spiegel` transfers every change to an external database within about a second, for analysis or as a running backup. Changes are logged in SQLite even if the target is currently unreachable, and transferred later. Password hashes, terminal tokens, phone keys and the session key are not transferred. Values changed in the external database do not flow back.

Preparing PostgreSQL (on the database server):

```bash
sudo -u postgres psql -c "CREATE USER tapgrid_spiegel PASSWORD 'geheim';"
sudo -u postgres psql -c "CREATE DATABASE tapgrid OWNER tapgrid_spiegel;"
```

For MariaDB accordingly `CREATE DATABASE tapgrid; CREATE USER 'tapgrid_spiegel'@'%' IDENTIFIED BY 'geheim'; GRANT ALL ON tapgrid.* TO 'tapgrid_spiegel'@'%';`. The service creates the tables itself.

On the tapGrid server:

```bash
sudo apt install -y python3-psycopg2      # for MariaDB: python3-pymysql
sudo nano /etc/tapgrid/config.ini         # section [spiegel]: aktiv = ja, typ, host, benutzer, passwort
sudo -u tapgrid tapgrid-spiegel --voll    # initial transfer, shows the number of records
sudo systemctl enable --now tapgrid-spiegel
sudo -u tapgrid tapgrid-spiegel --status
```

The status is shown in the web interface under **Settings → Mirroring to external database**: green “In sync” with backlog 0, red with an error message if the target cannot be reached. Switch off: `sudo -u tapgrid tapgrid-spiegel --aus` and `sudo systemctl disable --now tapgrid-spiegel`.

An SQLite file on a mounted NAS drive also works as a target (`typ = sqlite`, `datei = /mnt/nas/tapgrid_spiegel.db`; the user `tapgrid` must be allowed to write there). Mirroring is tested with PostgreSQL 16 and SQLite; MariaDB is implemented but not yet checked against a real server.

### 5.8 Alternative: installing from source

Only for working on the program itself. The project is then in your own home folder, and everything runs under your own user. Do not run the packages from 5.1 and the source installation at the same time.

```bash
sudo apt install -y git unzip i2c-tools util-linux-extra chrony sqlite3 \
     python3-flask python3-openpyxl python3-reportlab python3-waitress python3-cryptography nginx \
     python3-pyqt6 libgbm1 libdrm2 libegl1 python3-spidev python3-gpiozero python3-lgpio python3-smbus
git clone https://github.com/franzhefekranz/tapGrid.git ~/tapgrid
cd ~/tapgrid && mkdir -p daten && cp config.example.ini config.ini
nano config.ini                            # datenbank = /home/<user>/tapgrid/daten/tapgrid.db
python3 tools/init_db.py                   # asks for the administrator's user name and password
sudo sh tools/zertifikat.sh "$(hostname)" 192.168.178.50
sudo cp systemd/nginx-tapgrid.conf /etc/nginx/sites-available/tapgrid
sudo ln -sf /etc/nginx/sites-available/tapgrid /etc/nginx/sites-enabled/tapgrid
sudo rm -f /etc/nginx/sites-enabled/default && sudo nginx -t && sudo systemctl reload nginx
```

The service files in `systemd/` are written for the user `pi`. After copying, switch the copies to your own user (the files in the project folder stay unchanged so that `git pull` runs cleanly):

```bash
sudo cp systemd/tapgrid-web.service systemd/tapgrid-terminal-lcd.service /etc/systemd/system/   # as needed
sudo sed -i "s/^User=pi$/User=$USER/; s#/home/pi#$HOME#g; s/chown pi:pi/chown $USER:$USER/" /etc/systemd/system/tapgrid-*.service
sudo systemctl daemon-reload && sudo systemctl enable --now tapgrid-web tapgrid-terminal-lcd
```

Updates: `cd ~/tapgrid && git pull`, then restart the services. The commands in the following chapters are then `python3 -m zeit.rfid_mfrc522` instead of `tapgrid-lesertest`, `nano ~/tapgrid/config.ini` instead of `/etc/tapgrid/config.ini`, `~/tapgrid/tools/puffer_einrichten.sh` instead of `tapgrid-puffer-einrichten`; set up the backup (8.1) via `crontab`. Switching to the packages: 15.1.
