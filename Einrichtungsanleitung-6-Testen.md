## 6. Testen

Alle Befehle im Ordner `~/tapgrid` ausführen.

### 6.1 RFID-Leser

```bash
python3 -m zeit.rfid_mfrc522
```

Erwartet: `RC522 Version: 0x92 – Karte vorhalten`. Originale Chips melden 0x91 oder 0x92, Nachbauten oft 0x12, 0x88 oder 0xB2; das funktioniert ebenfalls. Beim Vorhalten einer Karte erscheint `UID: 04A1B2C3` o. ä. **Diese UIDs notieren**, falls du Karten vorab zuordnen willst. Beenden mit Strg+C.

| Ausgabe | Ursache |
| --- | --- |
| `RC522 antwortet nicht (VersionReg=0x00)` oder `0xFF` | Terminal-Dienst vorher anhalten (`sudo systemctl stop tapgrid-terminal tapgrid-terminal-lcd`); Verdrahtung nach Beschriftung prüfen (meist MISO/MOSI vertauscht, SDA nicht an Pin 24 oder 3,3 V fehlt); Stiftleiste am RC522 verlötet? RST testweise an 3,3 V. SPI-Schleifentest: MISO (Pin 21) und MOSI (Pin 19) am Pi brücken, `python3 -c "import spidev; s = spidev.SpiDev(); s.open(0, 0); print(s.xfer2([0x12, 0x34]))"` muss `[18, 52]` zeigen – dann ist der Pi in Ordnung und das Modul vermutlich defekt |
| `No such file or directory: /dev/spidev0.0` | SPI nicht aktiviert (4.2) oder kein Neustart |
| Version ok, aber keine UID | Karte ist kein 13,56-MHz-Typ (z. B. 125-kHz-Karte) oder zu weit entfernt |

### 6.2 Terminal

Per SSH oder an der Textkonsole starten; das Terminal erscheint bildschirmfüllend auf dem Display des Pi (ohne Desktop):

```bash
cd ~/tapgrid
python3 -m terminal.terminal
```

Das Terminal startet im Vollbild mit Uhr und dem Hinweis „Bitte Karte vorhalten“. Unten steht „RFID-Leser bereit“. Eine noch nicht zugeordnete Karte vorhalten: Der Bildschirm wird rot („Karte unbekannt“), die rote LED leuchtet, der Summer gibt einen langen Ton. Beenden: 5× schnell oben links tippen oder Strg+Q.

![Bild 2: Terminal nach dem Start](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild02.png)

**LCD-Client:** statt des Touch-Terminals `python3 -m terminal.headless` starten (geht auch per SSH). Das Display zeigt „tapGrid startet“, dann Datum, Uhrzeit und „Karte vorhalten“. Bleibt es leer oder zeigt nur Kästchen: Kontrast am Potentiometer drehen und `lcd_adresse` prüfen. Steht in Zeile 2 „! Server offline“, stimmen Adresse, Token oder `ca.crt` nicht (Meldung in der Konsole). Beenden mit Strg+C.

### 6.3 Weboberfläche

```bash
# auf dem Server: Anwendung im Vordergrund starten (nginx läuft bereits, 5.5)
cd ~/tapgrid && python3 -m waitress --listen=127.0.0.1:8080 web.app:app
```

Im Browser am PC `https://tapgrid.local` (oder die IP-Adresse) öffnen und mit dem Admin-Konto anmelden. Dann in dieser Reihenfolge:

1. **Einstellungen**: Firmenname, Bundesland und Standardsprache eintragen, speichern.
2. **Mitarbeiter → + Neuer Mitarbeiter**: sich selbst als Test anlegen.
3. **Karten**: die in 6.2 gelesene unbekannte Karte dem Testmitarbeiter zuordnen.
4. Terminal erneut starten, Karte vorhalten: grün „KOMMEN“.
5. In der Weboberfläche unter **Meine Zeiten** des Testmitarbeiters die Buchung prüfen.

Beide Programme danach mit Strg+C bzw. Strg+Q beenden; den Dauerbetrieb übernimmt der Autostart.
