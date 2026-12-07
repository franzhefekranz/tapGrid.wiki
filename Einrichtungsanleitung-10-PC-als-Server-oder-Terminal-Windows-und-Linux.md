## 10. PC als Server oder Terminal (Windows und Linux)

Server und Terminals müssen keine Raspberry Pis sein. Jeder Windows- oder Linux-PC kann Server sein, als Stempelstation mit USB-Leser dienen oder beides. Alle Arten lassen sich mischen: Ein Windows-Server bedient Pi-Terminals, ESP32-Terminals, Handys und PC-Terminals genauso wie ein Pi-Server, denn alle buchen über dieselbe HTTPS-Schnittstelle.

| Aufgabe | Windows 10/11 | Linux-PC (Debian, Ubuntu, Mint) |
| --- | --- | --- |
| Server | Installer mit Aufgabe „Server“ (10.2) | deb-Paket (10.3) |
| Server, der selbst stempelt | dazu das Terminal-Programm (10.2, Schritt 8) | `sudo tapgrid-rolle pc-terminal` (10.3) |
| nur Terminal, bucht beim Server | Installer ohne „Server“ (10.4) | deb-Paket + `sudo tapgrid-rolle client` (10.5) |

Pakete herunterladen: Kapitel 15. Leser für PCs: 15.5.

### 10.1 Was ein Server-PC braucht

- **Läuft immer**, solange gestempelt wird: kein Energiesparmodus, kein Ruhezustand. Fällt der Server aus, puffern die Terminals und reichen nach, die Weboberfläche ist aber weg.
- **Feste IP-Adresse** im Firmennetz (im Router dem PC immer dieselbe Adresse geben). Terminals und Handys sprechen den Server über diese Adresse an, und sie steht im Zertifikat.
- **Firewall** offen für TCP 443 (HTTPS) und 80 (Stammzertifikat, Weiterleitung), für Pi-Terminals zusätzlich UDP 123 (Uhrzeit).
- **Datensicherung:** Die Pakete sichern die Datenbank jede Nacht um 02:15 und heben 30 Tage auf. Diese Sicherungen liegen auf demselben PC – den Sicherungsordner zusätzlich in die vorhandene Datensicherung (NAS, Server-Backup) aufnehmen.
- **Uhrzeit:** Der Server stempelt mit seiner Uhrzeit. Windows und Linux stellen sie selbst über das Internet bzw. die Domäne. Pi-Terminals holen ihre Uhrzeit vom Server (4.7); dafür muss der PC Zeitserver sein (10.2 Schritt 6, 10.3 Schritt 4).

Ein vorhandener Firmenserver eignet sich gut, wenn er ohnehin dauernd läuft und gesichert wird. Eine virtuelle Maschine ist nicht nötig: tapGrid läuft direkt unter Windows oder Linux.

### 10.2 Windows-PC als Server

1. Dem PC im Router eine feste Adresse geben, z. B. `192.168.178.20`.
2. `tapGrid-Setup-<Version>.exe` als Administrator ausführen und die Aufgaben **Server auf diesem PC**, **Stammzertifikat vertrauen** und **Firewall öffnen** angehakt lassen (Einzelheiten 15.3).
3. Am Ende zeigt der Editor das erste Passwort; der Browser öffnet `https://localhost/`. Mit `admin` und diesem Passwort anmelden, neues Passwort vergeben, Datei `C:\ProgramData\tapGrid\ERSTES_PASSWORT.txt` löschen.
4. In der Weboberfläche Firma, Bundesland und Mitarbeiter anlegen (Bedienungsanleitung, Kapitel 4 und 5).
5. **Energieoptionen:** Einstellungen → System → Netzbetrieb und Energiesparen → Bildschirm darf ausgehen, aber **Energiesparmodus: Nie**. Windows-Updates mit Neustart in die Nacht legen (Einstellungen → Windows Update → Erweiterte Optionen → Nutzungszeit). Nach einem Neustart startet der Server von selbst, auch ohne Anmeldung.
6. **Zeitserver für Pi-Terminals** (nur nötig, wenn Pi-Terminals dazukommen) – in einer PowerShell als Administrator:

```bash
reg add HKLM\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer /v Enabled /t REG_DWORD /d 1 /f
reg add HKLM\SYSTEM\CurrentControlSet\Services\W32Time\Config /v AnnounceFlags /t REG_DWORD /d 5 /f
sc.exe config w32time start= auto
net stop w32time; net start w32time
netsh advfirewall firewall add rule name="tapGrid Zeit" dir=in action=allow protocol=UDP localport=123
```

Auf den Pi-Terminals in `/etc/chrony/conf.d/tapgrid.conf` statt `tapgrid.local` die IP des PCs eintragen (4.7).
7. **Datensicherung:** jede Nacht nach `C:\ProgramData\tapGrid\daten\sicherung` (geplante Aufgabe „tapGrid Sicherung“), sofort über Startmenü → tapGrid → **Jetzt sichern**. Diesen Ordner in die Firmensicherung aufnehmen.
8. **Am Server-PC selbst stempeln:** USB-Leser anschließen und **tapGrid Terminal** starten. Es bucht direkt in die Datenbank, ohne Token. Für einen Stempel-PC am Eingang beim Installieren **Terminal bei der Anmeldung starten** anhaken und in der `config.ini` `vollbild = ja` setzen (Beenden mit Strg+Q).

Danach die Terminals anlegen (5.6) und Handys einrichten (Kapitel 14) – mit der IP des PCs, z. B. `https://192.168.178.20`.

### 10.3 Linux-PC als Server

1. Feste Adresse wie in 10.2 Schritt 1.
2. Paket installieren: `sudo apt install ./tapgrid_<Version>_all.deb`. Die Ausgabe zeigt Adresse und erstes Passwort (auch in `/var/lib/tapgrid/ERSTES_PASSWORT.txt`). Anmelden, Passwort ändern, Datei löschen.
3. **Firewall** (falls `ufw` aktiv ist):

```bash
sudo ufw allow 80/tcp && sudo ufw allow 443/tcp && sudo ufw allow 123/udp
```

4. **Zeitserver für Pi-Terminals:** `sudo apt install chrony`, dann in `/etc/chrony/conf.d/tapgrid.conf` die Zeilen `allow 192.168.0.0/16` und `local stratum 10` eintragen (Netz anpassen) und `sudo systemctl restart chrony`.
5. **Ruhezustand abschalten** (Desktop-PCs schlafen sonst ein):

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

6. **Datensicherung:** jede Nacht nach `/var/lib/tapgrid/sicherung` (Timer `tapgrid-sicherung.timer`), sofort mit `sudo systemctl start tapgrid-sicherung`. Den Ordner in die Firmensicherung aufnehmen.
7. **Am Server-PC selbst stempeln:** `sudo tapgrid-rolle pc-terminal`, dann in der Weboberfläche unter **Terminals** ein Terminal anlegen und dessen Token in `/etc/tapgrid/config.ini` unter `[client]` eintragen. Den eigenen Benutzer in die Gruppe `tapgrid` aufnehmen (`sudo adduser $USER tapgrid`, neu anmelden) und **tapGrid Terminal** aus dem Startmenü starten. Unter Linux bucht das Terminal am Server über HTTPS wie ein Client, weil nur der Dienst die Datenbank beschreiben darf.

**Einzelplatz-Notebook (Variante D, 0.6):** Ein Notebook ist kein Dauer-Server; deshalb gelten hier Abweichungen:

- Windows: im Installer zusätzlich die Aufgabe **Einzelplatz für Selbstständige** anhaken. Linux: nach der Installation `sudo tapgrid-server --einrichten --einzelplatz`. Beides schaltet Einzelplatzmodus, Mobil stempeln, Aufträge und Montagetage ein; nachträglich auch unter **Einstellungen → Einzelplatz** (Bedienungsanleitung 5.3).
- Eine feste IP-Adresse ist nicht nötig, Zeitserver, Terminals und das Abschalten des Ruhezustands entfallen (Schritte 1, 4–6 bzw. 1, 3–5 überspringen; die Firewall für 443/tcp bleibt offen).
- Wechselt das Netz (Büro-WLAN, Handy-Hotspot), nimmt der Server die neue IP-Adresse binnen 30 Sekunden ins Zertifikat auf, unter Linux über einen NetworkManager-Hook. Die aktuellen Adressen stehen unter **Mobil stempeln**. Im Hotspot ist das Notebook ein Gast im Netz des Handys; das Handy erreicht es unter der dort angezeigten Adresse (meist `192.168.43.x` oder `172.20.10.x`). Findet die App sie nicht von selbst, trägt man sie einmal in der App ein (Bedienungsanleitung 3.7).
- Ohne gemeinsames Netz: Datei aus der Handy-App exportieren und am Notebook einlesen (Bedienungsanleitung 4.11).

### 10.4 Windows-PC als Terminal

1. Auf dem **Server** in der Weboberfläche **Terminals** → Name (z. B. „Büro Empfang“) → **Anlegen**; Serveradresse und Token notieren (5.6).
2. Auf dem Terminal-PC `tapGrid-Setup-<Version>.exe` ausführen, **Server auf diesem PC** abhaken, **Terminal bei der Anmeldung starten** anhaken.
3. Stammzertifikat des Servers holen: im Browser `http://<Server>/ca.crt` öffnen (Pi-Server, Linux-Server oder Windows-Server) und die Datei als `C:\ProgramData\tapGrid\ca.crt` speichern. Lädt sie nicht, `https://<Server>/ca.crt` nehmen und die Warnung einmal bestätigen.
4. Startmenü → tapGrid → **Konfiguration bearbeiten** und ändern:

```bash
[allgemein]
modus = client

[client]
server_url = https://192.168.178.20
token = <Token aus Schritt 1>
ca_datei = C:\ProgramData\tapGrid\ca.crt

[terminal]
name = Büro Empfang
leser = tastatur        ; oder pcsc (15.5)
vollbild = ja           ; Stempel-PC am Eingang
```

5. **tapGrid Terminal** starten; die Statuszeile unten zeigt den Leser und die Verbindung zum Server. Eine Karte vorhalten. Unbekannte Karten erscheinen auf dem Server unter **Karten**.

Ohne Netz puffert das Terminal in `C:\ProgramData\tapGrid\puffer.jsonl` und reicht nach. Die Uhrzeit des PCs stellt Windows; gepufferte Buchungen tragen die Zeit des PCs.

### 10.5 Linux-PC als Terminal

1. Terminal auf dem Server anlegen wie in 10.4 Schritt 1.
2. Auf dem PC:

```bash
sudo apt install ./tapgrid_<Version>_all.deb
sudo tapgrid-rolle client
sudo curl -o /etc/tapgrid/ca.crt http://<Server>/ca.crt
sudo adduser $USER tapgrid           # danach ab- und wieder anmelden
sudo nano /etc/tapgrid/config.ini    # [client] server_url, token; [terminal] name, leser
```

3. **tapGrid Terminal** aus dem Startmenü starten. Automatisch bei der Anmeldung: `mkdir -p ~/.config/autostart && cp /usr/share/applications/tapgrid-terminal.desktop ~/.config/autostart/`.

`tapgrid-rolle client` schaltet Weboberfläche und nginx auf diesem PC ab und legt den Offline-Puffer in `/var/lib/tapgrid-puffer` an. PC/SC-Leser: 15.2.
