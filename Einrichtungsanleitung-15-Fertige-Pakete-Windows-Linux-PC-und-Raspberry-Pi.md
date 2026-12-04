## 15. Fertige Pakete: Windows, Linux-PC und Raspberry Pi

Statt Kapitel 5 und 7 von Hand gibt es fertige Pakete. Sie stehen bei jeder Version unter **Releases** im GitHub-Projekt (`https://github.com/franzhefekranz/tapGrid/releases`):

| Datei | für | enthält |
| --- | --- | --- |
| `tapGrid-Setup-<Version>.exe` | Windows 10/11 (64 Bit) | Installer: Server mit Weboberfläche (startet mit Windows), Terminal-Programm |
| `tapGrid-portabel-<Version>.zip` | Windows, ohne Installation | dasselbe zum Entpacken, z. B. auf einen USB-Stick; alle Daten im Programmordner |
| `tapgrid_<Version>_all.deb` | Debian, Ubuntu, Raspberry Pi OS (PC und Pi) | Server hinter nginx/HTTPS, Terminal-Programm, Werkzeuge |
| `tapgrid-raspberry_<Version>_all.deb` | zusätzlich am Raspberry Pi | RC522, LEDs/Summer, LCD 1602, Touch-Terminal ohne Desktop, RTC, Offline-Puffer |

Alle Pakete legen beim ersten Start den Administrator **admin** mit einem **Zufallspasswort** an. Das Passwort steht in der Datei `ERSTES_PASSWORT.txt` (Ort siehe unten) und muss bei der ersten Anmeldung geändert werden; danach die Datei löschen. Ein Update behält Datenbank, Konfiguration und Zertifikate.

### 15.1 Raspberry Pi mit deb-Paket

Vorher wie gehabt: Raspberry Pi OS (Trixie oder Bookworm) installieren (Kapitel 2), Hardware anschließen (Kapitel 3), SPI/I²C, Display, feste Adresse und Uhrzeit einrichten (Kapitel 4). Dann die beiden Pakete herunterladen und installieren:

```bash
cd ~ && V=1.0.0
wget https://github.com/franzhefekranz/tapGrid/releases/download/v$V/tapgrid_${V}_all.deb \
     https://github.com/franzhefekranz/tapGrid/releases/download/v$V/tapgrid-raspberry_${V}_all.deb
sudo apt install ./tapgrid_${V}_all.deb ./tapgrid-raspberry_${V}_all.deb
```

`apt` holt alle benötigten Pakete (Flask, nginx, PyQt6, spidev …) selbst – auch die, die in Raspberry Pi OS Lite fehlen. Danach läuft der Server bereits: Die Ausgabe zeigt Adresse und erstes Passwort. Was der Pi zusätzlich tun soll, legt `tapgrid-rolle` fest:

| Befehl | Rolle |
| --- | --- |
| `sudo tapgrid-rolle server` | nur Server (Standard nach der Installation) |
| `sudo tapgrid-rolle server-touch` | Server und Touch-Terminal am selben Pi |
| `sudo tapgrid-rolle server-lcd` | Server und LCD-1602-Terminal |
| `sudo tapgrid-rolle client-touch` | nur Touch-Terminal, bucht beim Server |
| `sudo tapgrid-rolle client-lcd` | nur LCD-Terminal, bucht beim Server |
| `tapgrid-rolle` | zeigt Modus und eingeschaltete Dienste |

Bei den Client-Rollen anschließend in `/etc/tapgrid/config.ini` unter `[client]` `server_url` und `token` eintragen (Terminal in der Weboberfläche anlegen, 5.6) und das Stammzertifikat des Servers nach `/etc/tapgrid/ca.crt` kopieren (`scp pi@<Server>:/etc/tapgrid/ca.crt /tmp/ && sudo cp /tmp/ca.crt /etc/tapgrid/`). Offline-Puffer und Schreibschutz wie in 7.6 und 7.7; das Skript heißt im Paket `sudo tapgrid-puffer-einrichten`.

**Wo liegt was?**

| Was | Ort |
| --- | --- |
| Programm | `/usr/lib/tapgrid` (nicht ändern, wird bei Updates ersetzt) |
| Konfiguration | `/etc/tapgrid/config.ini` |
| Datenbank, erstes Passwort | `/var/lib/tapgrid/` (Datensicherung: `tapgrid.db`, siehe 8.1) |
| Zertifikate | `/etc/tapgrid/tls/`, Stammzertifikat zusätzlich `/etc/tapgrid/ca.crt` und `http://<Server>/ca.crt` |
| Dienste | `tapgrid-web`, `tapgrid-spiegel`, `tapgrid-terminal`, `tapgrid-terminal-lcd`, `tapgrid-puffer`, `tapgrid-rtc` (Benutzer `tapgrid`) |
| Befehle | `tapgrid-rolle`, `tapgrid-terminal`, `tapgrid-server`, `tapgrid-zertifikat`, `tapgrid-puffer-einrichten` |

**Update:** neue Pakete herunterladen und wieder mit `sudo apt install ./tapgrid_…deb ./tapgrid-raspberry_…deb` installieren; die Dienste starten selbst neu. **Entfernen:** `sudo apt remove tapgrid-raspberry tapgrid`; die Zeitdaten in `/var/lib/tapgrid` bleiben auch bei `purge` erhalten.

**Umstieg von einer Installation nach Kapitel 5:** alte Dienste abschalten (`sudo systemctl disable --now tapgrid-web tapgrid-terminal tapgrid-terminal-lcd tapgrid-spiegel`, Unit-Dateien aus `/etc/systemd/system` löschen), Pakete installieren, dann die alte Datenbank übernehmen:

```bash
sudo systemctl stop tapgrid-web
sudo cp ~/tapgrid/daten/tapgrid.db /var/lib/tapgrid/tapgrid.db
sudo chown tapgrid:tapgrid /var/lib/tapgrid/tapgrid.db
sudo systemctl start tapgrid-web
```

Die alten Zertifikate in `/etc/tapgrid/tls` bleiben gültig; Clients und Handys müssen nichts neu installieren. Einträge aus der alten `config.ini` (z. B. `[spiegel]`, `[hardware]`) nach `/etc/tapgrid/config.ini` übertragen.

### 15.2 Linux-PC (Debian, Ubuntu, Mint)

```bash
sudo apt install ./tapgrid_1.0.0_all.deb
```

Der PC ist danach Server mit Weboberfläche unter `https://<PC>/`. Das Terminal-Programm startet aus dem Startmenü (**tapGrid Terminal**) oder mit `tapgrid-terminal`; es arbeitet mit USB-Lesern (15.5). Soll der PC nur Terminal sein und beim Server buchen: in `/etc/tapgrid/config.ini` `modus = client`, `server_url`, `token` eintragen, Stammzertifikat nach `/etc/tapgrid/ca.crt` kopieren und `sudo systemctl disable --now tapgrid-web nginx`.

Für PC/SC-Leser (ACR122U) zusätzlich `sudo apt install pcscd python3-pyscard`. Bei ACR122U blockiert unter Linux oft das NFC-Kernelmodul den Leser: `echo "blacklist pn533_usb" | sudo tee /etc/modprobe.d/tapgrid-acr122u.conf` und neu starten.

### 15.3 Windows mit Installer

`tapGrid-Setup-<Version>.exe` ausführen (Administratorrechte). Die Aufgaben im Installer:

- **Server auf diesem PC** (Standard): Datenbank, Weboberfläche und HTTPS auf Port 443. Läuft als geplante Aufgabe „tapGrid Server“ beim Systemstart unter dem Konto SYSTEM – auch ohne angemeldeten Benutzer, ohne Fenster, nach einem Absturz startet sie nach einer Minute neu.
- **Stammzertifikat vertrauen:** trägt die tapGrid-CA in Windows ein, damit Edge, Chrome und Firefox auf diesem PC nicht warnen.
- **Firewall öffnen** für Port 80 und 443: nötig für Handys, andere PCs und Terminals.
- **Terminal bei der Anmeldung starten** (aus): für einen Stempel-PC am Eingang.

Am Ende zeigt der Installer das erste Passwort an und öffnet die Weboberfläche. Im Startmenü unter **tapGrid** stehen Weboberfläche, Terminal, **Konfiguration bearbeiten**, **Datenordner** und das **Stammzertifikat** (für Handys und andere PCs: Datei kopieren bzw. vom Handy `http://<PC>/ca.crt` öffnen).

| Was | Ort |
| --- | --- |
| Programm | `C:\Program Files\tapGrid` |
| Konfiguration, Datenbank, Zertifikate, erstes Passwort | `C:\ProgramData\tapGrid` (`config.ini`, `daten\tapgrid.db`, `tls\`, `ERSTES_PASSWORT.txt`) |

Nach einer Änderung der `config.ini` den Server neu starten: Aufgabenplanung → „tapGrid Server“ → Beenden, dann Ausführen (oder den PC neu starten). **Update:** neuen Installer drüber installieren. **Deinstallieren:** Windows-Einstellungen → Apps; `C:\ProgramData\tapGrid` mit den Zeitdaten bleibt erhalten.

Sind Port 443 oder 80 schon belegt (z. B. IIS), in der `config.ini` unter `[server]` andere Ports eintragen (z. B. `https_port = 8443`); die Adresse lautet dann `https://<PC>:8443/`. Für Handys (Kapitel 14) muss der PC eine feste IP haben; der Server stellt sein Zertifikat beim Start automatisch auf die aktuellen IP-Adressen aus und behält die bisherigen.

### 15.4 Windows portabel

`tapGrid-portabel-<Version>.zip` entpacken, z. B. nach `D:\tapGrid` oder auf einen USB-Stick, und **tapGrid starten.cmd** doppelklicken. Ein Konsolenfenster zeigt Adresse und erstes Passwort, der Browser öffnet sich. Beenden: Fenster schließen. Alle Daten (`config.ini`, `daten\`, `tls\`, `ERSTES_PASSWORT.txt`) liegen im entpackten Ordner – erkennbar an der Datei `portabel.txt`. Gedacht zum Ausprobieren, für Vorführungen oder einen einzelnen Stempel-PC; für den Dauerbetrieb den Installer nehmen.

### 15.5 USB-Leser am PC

Am PC (Windows oder Linux) stempelt das Terminal-Programm mit einem USB-Leser. Es funktionieren dieselben Karten wie am Pi:

| Eigenschaft | Wert |
| --- | --- |
| Frequenz | 13,56 MHz, ISO/IEC 14443 Typ A |
| Karten/Tags | MIFARE Classic 1K/4K (übliche Karten und Schlüsselanhänger), MIFARE Ultralight, NTAG213/215/216, DESFire, MIFARE Plus |
| gelesen wird | nur die Seriennummer (UID, 4 oder 7 Byte); nichts wird geschrieben, kein Schlüssel nötig |
| **nicht** geeignet | 125-kHz-Leser und -Karten (EM4100/EM4102, T5577, HID Prox) – viele billige „RFID USB Reader“ sind 125 kHz |

Zwei Arten von Lesern, eingestellt in der `config.ini` unter `[terminal]`:

- **`leser = tastatur`** (Standard am PC): Leser, die die Nummer wie eine Tastatur tippen und mit Enter abschließen (Suchbegriff „13.56 MHz USB reader keyboard emulation“). Kein Treiber nötig. Das Terminalfenster muss im Vordergrund sein.
- **`leser = pcsc`**: Leser mit PC/SC-Treiber, z. B. **ACR122U**, ACR1252U, Identiv uTrust. Funktioniert auch, wenn das Fenster nicht im Vordergrund ist. Bei mehreren Lesern mit `pcsc_leser = ACR122` (Teil des Namens) den richtigen wählen.

**Schreibweise der Kartennummer:** Der RC522 und PC/SC-Leser liefern die UID als Hex, z. B. `A1B2C3D4`. Tastatur-Leser tippen sie oft dezimal und mit umgedrehter Bytefolge, z. B. `3569595041`. Mit `uid_format = auto` (Standard) erkennt tapGrid das selbst und sucht beim Stempeln alle Schreibweisen ab – eine am Pi angelernte Karte passt also auch am PC und umgekehrt. Nur wenn ein Leser ungewöhnlich ausgibt, das Format fest einstellen: `hex`, `hex_umgekehrt`, `dez` oder `dez_umgekehrt`. Auch beim Zuordnen einer Karte in der Weboberfläche (Feld Kartennummer) darf die dezimale Nummer eines USB-Lesers eingegeben werden; sie wird umgerechnet.

**Testen:** Editor öffnen und Karte an den Tastatur-Leser halten – die Nummer erscheint als Text. Im Terminal-Programm zeigt die Statuszeile „Tastatur-/USB-Leser aktiv“ bzw. „RFID-Leser bereit (ACS ACR122U …)“. Eine unbekannte Karte erscheint in der Weboberfläche unter **Karten** und kann dort zugeordnet werden.

**PC als Stempelstation, Server woanders:** in der `config.ini` `modus = client`, unter `[client]` `server_url` und `token` (Terminal in der Weboberfläche anlegen, 5.6), `ca_datei` auf das Stammzertifikat des Servers. Fällt das Netz aus, puffert das Terminal in `puffer.jsonl` im Konfigurationsordner und reicht nach.

### 15.6 Fehlerbehebung Pakete

| Problem | Ursache | Lösung |
| --- | --- | --- |
| `apt install` meldet fehlende Abhängigkeiten | Paketquellen veraltet | `sudo apt update`, dann erneut |
| nach der Installation „502 Bad Gateway“ | Dienst `tapgrid-web` läuft nicht | `sudo systemctl status tapgrid-web`, `journalctl -u tapgrid-web -n 50` |
| nginx startet nicht, Port 80 belegt | andere Webseite/Apache | `sudo ss -ltnp \| grep -E ':80 \|:443 '`; anderen Dienst abschalten |
| erstes Passwort verloren | – | `sudo cat /var/lib/tapgrid/ERSTES_PASSWORT.txt` bzw. `C:\ProgramData\tapGrid\ERSTES_PASSWORT.txt`; schon geändert und vergessen: `sudo -u tapgrid tapgrid-server --passwort-zuruecksetzen admin` bzw. unter Windows in einer Eingabeaufforderung als Administrator `"C:\Program Files\tapGrid\tapgrid-server.exe" --passwort-zuruecksetzen admin` |
| Windows: Weboberfläche nicht erreichbar | Aufgabe läuft nicht oder Port belegt | Aufgabenplanung → „tapGrid Server“ → Verlauf; zum Testen `tapgrid-server.exe` in einer Eingabeaufforderung starten, die Meldungen zeigen den Fehler |
| Windows: Browser warnt trotzdem | Zertifikat nicht vertraut | Startmenü → tapGrid → Stammzertifikat → Zertifikat installieren → Lokaler Computer → „Vertrauenswürdige Stammzertifizierungsstellen“ |
| `http://<PC>/ca.crt` meldet 404 oder lädt nicht | Port 80 unter Windows schon belegt (IIS, http.sys) | Stammzertifikat über `https://<PC>/ca.crt` laden (Warnung einmal bestätigen) oder Datei aus dem Startmenü kopieren |
| Tastatur-Leser bucht nicht | Terminalfenster nicht im Vordergrund, `leser` nicht `tastatur` | Fenster anklicken; `config.ini` prüfen |
| Karte am PC „unbekannt“, am Pi bekannt | 125-kHz-Leser oder ungewöhnliches Format | Leser prüfen (13,56 MHz?); im Editor angezeigte Nummer mit der UID in der Weboberfläche vergleichen, `uid_format` fest einstellen |
| PC/SC: „Kein PC/SC-Leser gefunden“ | Treiber/Dienst fehlt | Windows: Treiber des Herstellers; Linux: `pcscd` installieren, bei ACR122U `pn533_usb` sperren (15.2) |
