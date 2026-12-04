## 14. Mobil stempeln mit dem Handy

Mitarbeiter im Außendienst, im Homeoffice oder auf Montage (auch im Ausland) stempeln mit dem Handy. Es gibt keine App aus dem App Store: Das Handy öffnet die Seite `https://<Server>/mobil/` und legt sie als Web-App auf den Startbildschirm. Die Buchungen werden auf dem Handy gespeichert und übertragen, sobald es wieder im Firmen-WLAN ist. **Der Server bleibt von außen unerreichbar**; Port 443 wird nicht freigegeben, ein VPN ist nicht nötig.

### 14.1 Wie es funktioniert

- **Koppeln:** HR erzeugt einen Kopplungscode (8 Zeichen, 24 h, einmalig). Beim Koppeln im Firmen-WLAN erhält das Handy einen eigenen 256-Bit-Schlüssel. Der Browser speichert ihn als nicht auslesbaren Schlüssel (WebCrypto, `extractable=false`); auch der Mitarbeiter selbst kann ihn nicht kopieren.
- **Stempeln:** Jede Buchung erhält eine laufende Nummer, die Handyzeit in UTC, Zeitzone und UTC-Abstand, den Fingerabdruck der vorigen Buchung (Kette) und eine HMAC-SHA256-Signatur.
- **Übertragen:** sobald `/api/mobil/ping` erreichbar ist (also nur im Firmen-WLAN), beim Öffnen der App, beim Zurückwechseln in die App und jede Minute, solange sie offen ist. Doppelt gesendete Buchungen erkennt der Server an der Nummer.
- **Prüfen** (`zeit/mobil.py`): Signatur, lückenlose Kette, Abstand Handyuhr/Serveruhr seit der letzten Verbindung (verstellte Uhr, Toleranz 2 min; Zeitzonenwechsel zählen nicht), Zeit vor der letzten Übertragung, in der Zukunft oder älter als *n* Tage, Reihenfolge, Kommen/Gehen im Wechsel, Arbeitsblock länger als *n* Stunden.
- **Übernehmen:** Unauffällige Buchungen gelten sofort und stehen bei HR zur Stichprobe. Auffällige werden mit Begründung als „nicht validiert“ eingetragen und erscheinen zusätzlich unter **Validierung**.
- **Zeitzonen:** gespeichert werden Ortszeit (bestimmt Arbeitstag und angezeigte Uhrzeit) und UTC (für Dauer, Pausen und Saldo). Eine Schicht von 07:30 bis 17:15 Ortszeit in Shanghai ergibt 9:45 brutto, auch wenn der Server in Deutschland steht.

**Grenzen, die man kennen sollte:** Wer die Handyuhr kurz verstellt, bucht und sie vor der nächsten Verbindung zurückstellt, wird nicht immer erkannt (der Abstand ist dann wieder gleich); erkannt werden aber unplausible Reihenfolgen und Lücken. Ganz ausschließen lässt sich das nur mit Firmenhandys, deren Uhrzeit per MDM gesperrt ist. Wer die Browserdaten löscht, verliert noch nicht übertragene Buchungen (sie lassen sich nicht fälschen, aber unterdrücken) – fehlende Zeiten fallen beim Mitarbeiter selbst auf. Mobil stempeln ersetzt also nicht das Vertrauen, macht Manipulation aber aufwendig und sichtbar; die Stichprobe durch HR gehört dazu.

### 14.2 Server vorbereiten

1. **Einschalten:** Weboberfläche → **Einstellungen** → **Mobil stempeln mit dem Handy erlauben**. Bei Bedarf die beiden Prüfgrenzen anpassen (Standard: 30 Tage, 14 Stunden).
2. **nginx aktualisieren** (nur bei Installationen vor Dezember 2026): Die neue `systemd/nginx-tapgrid.conf` liefert das Stammzertifikat unter `http://<Server>/ca.crt` aus, damit es aufs Handy kommt.

```bash
cd ~/tapgrid && git pull
sudo cp systemd/nginx-tapgrid.conf /etc/nginx/sites-available/tapgrid
sudo nginx -t && sudo systemctl reload nginx && sudo systemctl restart tapgrid-web
```

3. **Adresse festlegen:** Handys lösen `.local`-Namen nicht zuverlässig auf. Die feste IP verwenden, z. B. `https://192.168.178.50/mobil/`. Sie muss im Zertifikat stehen (5.5, zweiter Parameter). **Immer dieselbe Adresse benutzen** – Speicher und Schlüssel gehören zur Adresse; mit einer anderen Adresse ist das Handy nicht gekoppelt.
4. **WLAN:** Das Handy muss im Firmen-WLAN den Server erreichen. Ein Gäste-WLAN mit Client-Isolation funktioniert nicht.

### 14.3 Stammzertifikat auf dem Handy installieren

Die Handy-Seite braucht eine sichere Verbindung (für Service Worker, Speicher und Schlüssel). Dafür muss das Handy der tapGrid-CA vertrauen. Einmal je Handy, im Firmen-WLAN:

**Android:**

1. In Chrome `http://192.168.178.50/ca.crt` öffnen (mit **http**); die Datei wird heruntergeladen.
2. **Einstellungen → Sicherheit und Datenschutz → Weitere Sicherheitseinstellungen → Verschlüsselung und Anmeldedaten → Zertifikat installieren → CA-Zertifikat** (Bezeichnungen je nach Hersteller etwas anders; in den Einstellungen nach „Zertifikat“ suchen). Warnung bestätigen und `ca.crt` aus den Downloads wählen.
3. Chrome neu starten und `https://192.168.178.50/mobil/` öffnen: kein Warnhinweis mehr.

**iPhone / iPad:**

1. In **Safari** `http://192.168.178.50/ca.crt` öffnen → **Zulassen**. Es erscheint „Profil geladen“.
2. **Einstellungen → Profil geladen** (oben) → **Installieren**, Code eingeben, **Installieren** bestätigen.
3. **Wichtig:** **Einstellungen → Allgemein → Info → Zertifikatsvertrauenseinstellungen** → bei „tapGrid CA …“ das volle Vertrauen einschalten. Ohne diesen Schritt bleibt die Warnung.

Danach koppelt der Mitarbeiter das Handy mit dem Code von HR (Bedienungsanleitung 3.7) und legt die Seite auf den Startbildschirm. Auf dem iPhone ist das wichtig: Safari darf Daten von Websites löschen, die sieben Tage nicht benutzt wurden; Web-Apps auf dem Home-Bildschirm sind davon ausgenommen.

### 14.4 NFC: mit Tag stempeln

- **Android (Chrome):** In der App erscheinen **NFC-Tag lesen** (die Firmenkarte oder ein beliebiger Tag ans Handy halten, Kommen/Gehen im Wechsel) und **Tag beschreiben**. Letzteres schreibt die Adresse `https://<Server>/mobil/?stempeln=1` auf einen beschreibbaren NFC-Aufkleber (NTAG213/215). Antippen öffnet dann die App und bucht sofort. Ein solcher Aufkleber kann z. B. im Firmenwagen oder am Homeoffice-Schreibtisch kleben. Firmenkarten (MIFARE Classic) lassen sich nicht beschreiben, nur lesen.
- **iPhone:** Websites dürfen dort kein NFC lesen. Zwei Wege: (a) einen wie oben beschriebenen Aufkleber verwenden – das iPhone zeigt beim Antippen eine Mitteilung, ein Tipp darauf öffnet die Seite und bucht; (b) in der App **Kurzbefehle → Automation → Neue Automation → NFC** den Tag einlesen, Aktion **URL öffnen** mit `https://<Server>/mobil/?stempeln=1`, **Sofort ausführen** wählen. Den Aufkleber beschreibt man einmal mit einem Android-Handy oder einer NFC-App.
- `?stempeln=kommen` bzw. `?stempeln=gehen` statt `?stempeln=1` bucht fest die eine Art (z. B. zwei Aufkleber an der Haustür).

### 14.5 Betrieb

- **Handy verloren oder ausgetauscht:** HR sperrt es unter **Mobil stempeln** und koppelt das neue mit einem neuen Code.
- **Mitarbeiter deaktiviert:** Kopplung mit neuem Code ist nicht mehr möglich; gekoppelte Handys sperren.
- **Zeit am Server:** Die Prüfung der Handyuhr vergleicht mit der Serveruhr. Diese muss stimmen (DS3231/Zeitserver, 4.5 und 4.6).
- **Protokoll:** Kopplungscodes, Kopplung, Sperren, Übertragungen (Anzahl, davon zur Prüfung) und Stichproben stehen unter **Protokoll**.
- **Spiegelung (5.7):** Die neuen Spalten der Buchungen (`ts_utc`, `tz`, `utc_offset`, `geraet_id`, `stichprobe`) legt der Spiegel-Dienst in der externen Datenbank selbst an. Die Tabelle `mobile_geraete` wird ohne Schlüssel und Kopplungscode gespiegelt.

| Problem | Ursache | Lösung |
| --- | --- | --- |
| „braucht eine sichere Verbindung (https)“ | Zertifikat fehlt/kein volles Vertrauen (iPhone) oder Seite mit `http://` geöffnet | 14.3 vollständig ausführen, Adresse mit `https://` |
| `http://…/ca.crt` lädt nicht | alte nginx-Konfiguration | 14.2 Schritt 2 |
| Zertifikatswarnung trotz installierter CA | Adresse steht nicht im Zertifikat | `zertifikat.sh` mit der IP erneut ausführen (5.5) |
| Koppeln: „Server nicht erreichbar“ | Handy nicht im Firmen-WLAN, Gäste-WLAN, Server aus | WLAN prüfen, im Browser `https://<Server>/api/mobil/ping` öffnen |
| Koppeln: „Mobil stempeln ist ausgeschaltet“ | Einstellung aus | 14.2 Schritt 1 |
| Viele Buchungen „Uhr des Handys wurde verstellt“ | automatische Uhrzeit am Handy aus oder Serveruhr falsch | am Handy automatische Uhrzeit einschalten; Serverzeit prüfen (`timedatectl`) |
| Nach Adresswechsel „nicht gekoppelt“ | Speicher gehört zur alten Adresse | alte Adresse weiter benutzen oder neu koppeln (offene Buchungen vorher mit alter Adresse übertragen) |
| Buttons NFC fehlen | iPhone oder Browser ohne Web NFC | normal; auf Android Chrome verwenden, iPhone siehe 14.4 |
