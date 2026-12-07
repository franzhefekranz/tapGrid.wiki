## 10. PC as server or terminal (Windows and Linux)

Server and terminals do not have to be Raspberry Pis. Any Windows or Linux PC can be the server, serve as a clocking station with a USB reader, or both. All kinds can be mixed: a Windows server serves Pi terminals, ESP32 terminals, phones and PC terminals just like a Pi server, because they all book via the same HTTPS interface.

| Task | Windows 10/11 | Linux PC (Debian, Ubuntu, Mint) |
| --- | --- | --- |
| Server | installer with the “Server” task (10.2) | deb package (10.3) |
| Server that also clocks | plus the terminal program (10.2, step 8) | `sudo tapgrid-rolle pc-terminal` (10.3) |
| Terminal only, books on the server | installer without “Server” (10.4) | deb package + `sudo tapgrid-rolle client` (10.5) |

Downloading the packages: chapter 15. Readers for PCs: 15.5.

### 10.1 What a server PC needs

- **Always on** while people clock in: no sleep, no hibernation. If the server fails, the terminals buffer and send the entries later, but the web interface is gone.
- **Fixed IP address** in the company network (have the router always give the PC the same address). Terminals and phones address the server via this address, and it is in the certificate.
- **Firewall** open for TCP 443 (HTTPS) and 80 (root certificate, redirect), for Pi terminals also UDP 123 (time).
- **Backup:** the packages back up the database every night at 02:15 and keep 30 days. These backups are on the same PC – also include the backup folder in the existing backup (NAS, server backup).
- **Time:** the server clocks with its own time. Windows and Linux set it themselves via the internet or the domain. Pi terminals get their time from the server (4.7); for that the PC has to be a time server (10.2 step 6, 10.3 step 4).

An existing company server is well suited if it runs permanently and is backed up anyway. A virtual machine is not needed: tapGrid runs directly on Windows or Linux.

### 10.2 Windows PC as server

1. Give the PC a fixed address in the router, e.g. `192.168.178.20`.
2. Run `tapGrid-Setup-<version>.exe` as administrator and leave the tasks **Server on this PC**, **Trust root certificate** and **Open firewall** ticked (details 15.3).
3. At the end the editor shows the first password; the browser opens `https://localhost/`. Log in with `admin` and this password, set a new password, delete the file `C:\ProgramData\tapGrid\ERSTES_PASSWORT.txt`.
4. In the web interface enter the company, state and employees (user manual, chapters 4 and 5).
5. **Power options:** Settings → System → Power & sleep → the screen may turn off, but **Sleep: Never**. Schedule Windows updates with restarts for the night (Settings → Windows Update → Advanced options → Active hours). After a restart the server starts by itself, even without anyone logging in.
6. **Time server for Pi terminals** (only needed if Pi terminals are added) – in a PowerShell as administrator:

```bash
reg add HKLM\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer /v Enabled /t REG_DWORD /d 1 /f
reg add HKLM\SYSTEM\CurrentControlSet\Services\W32Time\Config /v AnnounceFlags /t REG_DWORD /d 5 /f
sc.exe config w32time start= auto
net stop w32time; net start w32time
netsh advfirewall firewall add rule name="tapGrid Zeit" dir=in action=allow protocol=UDP localport=123
```

On the Pi terminals, enter the PC's IP instead of `tapgrid.local` in `/etc/chrony/conf.d/tapgrid.conf` (4.7).
7. **Backup:** every night to `C:\ProgramData\tapGrid\daten\sicherung` (scheduled task “tapGrid Sicherung”), immediately via Start menu → tapGrid → **Back up now**. Include this folder in the company backup.
8. **Clocking on the server PC itself:** connect a USB reader and start **tapGrid Terminal**. It books directly into the database, without a token. For a clocking PC at the entrance, tick **Start terminal at logon** during installation and set `vollbild = ja` in `config.ini` (exit with Ctrl+Q).

Then create the terminals (5.6) and set up phones (chapter 14) – with the PC's IP, e.g. `https://192.168.178.20`.

### 10.3 Linux PC as server

1. Fixed address as in 10.2 step 1.
2. Install the package: `sudo apt install ./tapgrid_<version>_all.deb`. The output shows the address and the first password (also in `/var/lib/tapgrid/ERSTES_PASSWORT.txt`). Log in, change the password, delete the file.
3. **Firewall** (if `ufw` is active):

```bash
sudo ufw allow 80/tcp && sudo ufw allow 443/tcp && sudo ufw allow 123/udp
```

4. **Time server for Pi terminals:** `sudo apt install chrony`, then add the lines `allow 192.168.0.0/16` and `local stratum 10` to `/etc/chrony/conf.d/tapgrid.conf` (adapt the network) and run `sudo systemctl restart chrony`.
5. **Switch off sleep** (desktop PCs go to sleep otherwise):

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

6. **Backup:** every night to `/var/lib/tapgrid/sicherung` (timer `tapgrid-sicherung.timer`), immediately with `sudo systemctl start tapgrid-sicherung`. Include the folder in the company backup.
7. **Clocking on the server PC itself:** `sudo tapgrid-rolle pc-terminal`, then create a terminal in the web interface under **Terminals** and enter its token in `/etc/tapgrid/config.ini` under `[client]`. Add your own user to the group `tapgrid` (`sudo adduser $USER tapgrid`, log in again) and start **tapGrid Terminal** from the start menu. On Linux the terminal on the server books via HTTPS like a client, because only the service may write the database.

**Single-user notebook (variant D, 0.6):** A notebook is not a permanent server; therefore the following differences apply:

- Windows: additionally tick the task **Single user for the self-employed** in the installer. Linux: after installation `sudo tapgrid-server --einrichten --einzelplatz`. Both switch on single-user mode, mobile clocking, orders and field assignment days; later also under **Settings → Single user** (user manual 5.3).
- A fixed IP address is not needed; time server, terminals and disabling sleep are dropped (skip steps 1, 4–6 or 1, 3–5; the firewall for 443/tcp stays open).
- If the network changes (office Wi-Fi, phone hotspot), the server adds the new IP address to the certificate within 30 seconds, on Linux via a NetworkManager hook. The current addresses are shown under **Mobile clocking**. On a hotspot the notebook is a guest in the phone's network; the phone reaches it under the address shown there (usually `192.168.43.x` or `172.20.10.x`). If the app does not find it by itself, enter it once in the app (user manual 3.7).
- Without a shared network: export a file from the phone app and import it on the notebook (user manual 4.11).

### 10.4 Windows PC as terminal

1. On the **server**, in the web interface **Terminals** → name (e.g. “Reception”) → **Create**; note the server address and token (5.6).
2. On the terminal PC run `tapGrid-Setup-<version>.exe`, untick **Server on this PC**, tick **Start terminal at logon**.
3. Get the server's root certificate: open `http://<server>/ca.crt` in the browser (Pi server, Linux server or Windows server) and save the file as `C:\ProgramData\tapGrid\ca.crt`. If it does not load, use `https://<server>/ca.crt` and confirm the warning once.
4. Start menu → tapGrid → **Edit configuration** and change:

```bash
[allgemein]
modus = client

[client]
server_url = https://192.168.178.20
token = <token from step 1>
ca_datei = C:\ProgramData\tapGrid\ca.crt

[terminal]
name = Reception
leser = tastatur        ; or pcsc (15.5)
vollbild = ja           ; clocking PC at the entrance
```

5. Start **tapGrid Terminal**; the status line at the bottom shows the reader and the connection to the server. Hold a card to the reader. Unknown cards appear on the server under **Cards**.

Without network the terminal buffers in `C:\ProgramData\tapGrid\puffer.jsonl` and sends the entries later. Windows sets the PC's time; buffered entries carry the PC's time.

### 10.5 Linux PC as terminal

1. Create the terminal on the server as in 10.4 step 1.
2. On the PC:

```bash
sudo apt install ./tapgrid_<version>_all.deb
sudo tapgrid-rolle client
sudo curl -o /etc/tapgrid/ca.crt http://<server>/ca.crt
sudo adduser $USER tapgrid           # then log out and in again
sudo nano /etc/tapgrid/config.ini    # [client] server_url, token; [terminal] name, leser
```

3. Start **tapGrid Terminal** from the start menu. Automatically at logon: `mkdir -p ~/.config/autostart && cp /usr/share/applications/tapgrid-terminal.desktop ~/.config/autostart/`.

`tapgrid-rolle client` switches off the web interface and nginx on this PC and creates the offline buffer in `/var/lib/tapgrid-puffer`. PC/SC readers: 15.2.
