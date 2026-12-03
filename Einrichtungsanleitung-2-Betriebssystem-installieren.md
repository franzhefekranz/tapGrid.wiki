## 2. Betriebssystem installieren

Welche Version von Raspberry Pi OS (64-bit) nötig ist, hängt vom Display ab. Nur ein Terminal mit **Touch-Display** braucht die Version **mit Desktop**, weil die Terminal-Oberfläche darauf läuft. Für ein Terminal mit LCD 1602 und für einen Server ohne Touch-Display (ganz ohne eigenes Terminal oder nur mit LCD) genügt **Raspberry Pi OS Lite (64-bit)** (2.2). Einen Desktop zum Verwalten gibt es dort bei Bedarf per Remotedesktop (4.8); der Pi selbst startet ohne Oberfläche.

1. Auf dem PC den **Raspberry Pi Imager** von raspberrypi.com installieren und starten.
2. **Gerät**: Raspberry Pi 4 (bzw. 5). **Betriebssystem**: Raspberry Pi OS (64-bit) bzw. Raspberry Pi OS Lite (64-bit), siehe oben. **Speicher**: die SD-Karte bzw. die SSD im USB-Adapter.
3. Bei der Frage nach Anpassungen **Einstellungen bearbeiten** wählen und eintragen:
   - Hostname: `tapgrid` (dann ist die Weboberfläche später unter `https://tapgrid.local` erreichbar)
   - Benutzername `pi` und ein sicheres Passwort. Ein anderer Name geht auch, dann in allen Pfaden dieser Anleitung `pi` ersetzen.
   - WLAN (falls kein Netzwerkkabel), WLAN-Land `DE`
   - Zeitzone `Europe/Berlin`, Tastatur `de`
   - Reiter **Dienste**: SSH aktivieren (Passwort-Authentifizierung)
4. Schreiben, Karte in den Pi stecken. Noch nicht einschalten, zuerst die Hardware anschließen (Abschnitt 3).

Netzwerkkabel ist für ein fest montiertes Terminal zuverlässiger als WLAN. Im Gehäuse ist dafür kein Ausschnitt vorgesehen; das Kabel läuft dann wie das Netzteilkabel durch den Kabeldurchlass in der Rückwand.

Anmelden per SSH vom PC (nach dem ersten Start):

```bash
ssh pi@tapgrid.local
```

### 2.1 Server: System auf der SSD

Der Server läuft dauerhaft und schreibt ständig in die Datenbank; eine SSD hält das deutlich länger aus als eine SD-Karte.

1. SSD in die GeeekPi-M.2-Adapterplatine einsetzen und mit einem USB-Adapter (oder direkt über die Platine am Pi) an den PC anschließen.
2. Im Raspberry Pi Imager als **Speicher** die SSD wählen und wie oben beschreiben (Hostname `tapgrid`).
3. Platine mit dem U-Verbinder an einen **blauen USB-3-Anschluss** des Pi stecken, keine SD-Karte einlegen, einschalten.

Neuere Pi 4 starten ohne SD-Karte automatisch von USB. Startet er nicht: einmal mit einer SD-Karte booten und `sudo raspi-config` → **Advanced Options → Boot Order → USB Boot** wählen, dann ohne Karte neu starten. Prüfen, dass das System wirklich auf der SSD läuft:

```bash
findmnt /            # erwartet: /dev/sda2 (SSD), nicht /dev/mmcblk0p2 (SD-Karte)
```

### 2.2 Lite für LCD-Terminals und Server ohne Touch-Display

Für ein Terminal mit LCD 1602 und für einen Server ohne Touch-Display im Imager **Raspberry Pi OS Lite (64-bit)** wählen (unter „Raspberry Pi OS (other)“). Es braucht keinen Desktop, startet schneller, braucht weniger Speicher und läuft als Client auch auf einem Pi Zero 2 W. Hostnamen je Terminal eindeutig vergeben, z. B. `terminal-werkstatt`; der Server heißt weiter `tapgrid`.
