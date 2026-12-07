## 6. Häufige Fragen und Fehlerbehebung

### Terminal und Karten

| Problem | Ursache | Lösung |
| --- | --- | --- |
| Terminal zeigt rot „Karte unbekannt“ | Karte ist niemandem zugeordnet | HR ordnet die Karte unter **Karten** zu (4.4) |
| Terminal zeigt rot „Karte gesperrt“ | Mitarbeiter ist inaktiv | HR oder Admin setzt den Mitarbeiter wieder auf aktiv |
| Terminal zeigt gelb „Schon gebucht“ | Karte innerhalb von 60 s erneut vorgehalten | nichts tun; nach 60 s ist wieder eine Buchung möglich |
| Karte piept nicht | Karte zu weit weg, schräg oder kein 13,56-MHz-Chip (MIFARE) | Karte flach und mittig auf das Symbol legen; Statuszeile am Terminal prüfen |
| Statuszeile „RFID-Leser Fehler“ | Leser nicht erreichbar | IT: Verkabelung und SPI prüfen (siehe README) |
| Terminal zeigt orange „GESPEICHERT“ | Server kurz nicht erreichbar | nichts tun, die Buchung wird nachgereicht; bei längerer Störung IT informieren |
| Terminal meldet „Terminal am Server nicht freigegeben“ | Terminal gesperrt oder Token falsch | Admin prüft unter **Terminals** |

### Zeiten und Weboberfläche

| Problem | Ursache | Lösung |
| --- | --- | --- |
| Falsch gestempelt (Gehen statt Kommen) | Umschaltlogik nach einer vergessenen Buchung | Korrekturantrag stellen; HR korrigiert den Tag |
| Tag zeigt ⚠ „Gehen fehlt“ | abends nicht ausgestempelt | Antrag „Buchung nachtragen“ mit Art **Gehen** |
| Minus am Tag trotz voller Anwesenheit | Pausenabzug nach Arbeitszeitgesetz | Spalte **Abzug** prüfen; gestempelte Pausen werden angerechnet |
| Urlaub fehlt im Saldo | Antrag noch offen | Status unter **Anträge** prüfen |
| Menüpunkt **Erfassen** fehlt | Rolle ist nicht „Mitarbeiter mit Selbsterfassung“ | bei HR nachfragen |
| Eigener Eintrag lässt sich nicht ändern | bereits validiert oder kein selbst erfasster Eintrag | Korrekturantrag stellen |
| „Keine Berechtigung“ | Funktion gehört zu einer höheren Rolle | bei HR oder Administrator nachfragen |
| „Ungültiges Formular-Token“ | Seite lag zu lange offen, Sitzung abgelaufen | Seite neu laden, ggf. neu anmelden |
| Anmeldung gesperrt | mehrere falsche Passwörter | kurz warten; bei vergessenem Passwort HR fragen |
| Handy: „braucht eine sichere Verbindung“ | Firmenzertifikat fehlt auf dem Handy oder die Seite wurde mit `http://` geöffnet | IT installiert das Zertifikat; Adresse mit `https://` öffnen |
| Handy: „Kein Firmen-WLAN – Buchungen bleiben gespeichert“ | nicht im Firmen-WLAN oder Server aus | im Firmen-WLAN die App öffnen; die Buchungen gehen nicht verloren |
| Handy: „Dieses Handy ist gesperrt“ / „nicht mehr gekoppelt“ | HR hat das Handy gesperrt oder die Kopplung gelöscht | bei HR melden; offene Buchungen per Antrag nachtragen |
| Handy: „Kopplungscode ungültig oder abgelaufen“ | Tippfehler, älter als 24 h oder schon benutzt | neuen Code bei HR holen |
| Mobile Buchung steht als „nicht validiert“ | Server hat etwas Auffälliges erkannt (Grund in der Notiz) | HR prüft unter **Validierung** |
| Browser meldet „Verbindung nicht privat“ | Stammzertifikat auf dem PC fehlt | IT richtet das Zertifikat ein; nicht einfach bestätigen |
| Weboberfläche in der falschen Sprache | Browsersprache oder gespeicherte Auswahl | unten auf der Seite die Sprache wählen oder unter **Passwort** festlegen |

*Die Screenshots stammen aus einer Testinstallation mit erfundenen Mitarbeitern. Die Bilder des Touch-Terminals und des LCD-Displays sind im Design des Terminal-Programms nachgestellt; auf dem echten Display können Schrift und Abstände leicht abweichen.*
