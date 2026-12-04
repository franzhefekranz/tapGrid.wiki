## 6. Testen

### 6.1 RFID-Leser

Terminal-Dienst anhalten (sonst ist der Leser belegt) und den Leser direkt abfragen:

```bash
sudo systemctl stop tapgrid-terminal tapgrid-terminal-lcd
sudo tapgrid-lesertest
```

Erwartet: `RC522 Version: 0x92 – Karte vorhalten`. Originale Chips melden 0x91 oder 0x92, Nachbauten oft 0x12, 0x88 oder 0xB2; das funktioniert ebenfalls. Beim Vorhalten einer Karte erscheint `UID: 04A1B2C3` o. ä. **Diese UIDs notieren**, falls du Karten vorab zuordnen willst. Beenden mit Strg+C, danach den Dienst wieder starten (`sudo systemctl start tapgrid-terminal-lcd` bzw. `tapgrid-terminal`).

| Ausgabe | Ursache |
| --- | --- |
| `RC522 antwortet nicht (VersionReg=0x00)` oder `0xFF` | Terminal-Dienst noch aktiv; Verdrahtung nach Beschriftung prüfen (meist MISO/MOSI vertauscht, SDA nicht an Pin 24 oder 3,3 V fehlt); Stiftleiste am RC522 verlötet? RST testweise an 3,3 V. SPI-Schleifentest: MISO (Pin 21) und MOSI (Pin 19) am Pi brücken, `python3 -c "import spidev; s = spidev.SpiDev(); s.open(0, 0); print(s.xfer2([0x12, 0x34]))"` muss `[18, 52]` zeigen – dann ist der Pi in Ordnung und das Modul vermutlich defekt |
| `No such file or directory: /dev/spidev0.0` | SPI nicht aktiviert (4.2) oder kein Neustart |
| Version ok, aber keine UID | Karte ist kein 13,56-MHz-Typ (z. B. 125-kHz-Karte) oder zu weit entfernt |

### 6.2 Terminal

Nach `tapgrid-rolle` läuft das Terminal bereits als Dienst. Das Touch-Terminal erscheint bildschirmfüllend mit Uhr und dem Hinweis „Bitte Karte vorhalten“; unten steht „RFID-Leser bereit“. Das LCD zeigt Datum, Uhrzeit und „Karte vorhalten“. Eine noch nicht zugeordnete Karte vorhalten: „Karte unbekannt“, die rote LED leuchtet, der Summer gibt einen langen Ton.

![Bild 2: Terminal nach dem Start](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild02.png)

Meldungen live ansehen:

```bash
journalctl -u tapgrid-terminal -f          # bzw. tapgrid-terminal-lcd
```

**LCD:** Bleibt es leer oder zeigt nur Kästchen, Kontrast am Potentiometer drehen und `lcd_adresse` prüfen (`i2cdetect -y 1`). Steht in Zeile 2 „! Server offline“, stimmen Adresse, Token oder `ca.crt` nicht (Meldung im Journal).

### 6.3 Weboberfläche

Im Browser am PC `https://<Hostname>.local` oder `https://<IP-Adresse>` öffnen (IP mit `hostname -I`) und mit `admin` und dem Passwort aus 5.4 anmelden. Die Zertifikatswarnung verschwindet, sobald das Stammzertifikat importiert ist (5.5). Dann in dieser Reihenfolge:

1. **Einstellungen**: Firmenname, Bundesland und Standardsprache eintragen, speichern.
2. **Mitarbeiter → + Neuer Mitarbeiter**: sich selbst als Test anlegen.
3. **Karten**: die in 6.2 gelesene unbekannte Karte dem Testmitarbeiter zuordnen.
4. Karte erneut vorhalten: grün „KOMMEN“.
5. In der Weboberfläche unter **Meine Zeiten** des Testmitarbeiters die Buchung prüfen.
