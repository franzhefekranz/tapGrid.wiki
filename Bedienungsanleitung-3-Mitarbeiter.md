## 3. Mitarbeiter

Als Mitarbeiter sehen Sie oben drei Menüpunkte: **Übersicht**, **Meine Zeiten** und **Anträge**. Rechts stehen Ihr Name, Ihre Rolle sowie **Passwort** und **Abmelden**.

### 3.1 Übersicht

Die Startseite zeigt auf einen Blick, wo Sie stehen.

![Bild 4: Übersicht eines Mitarbeiters](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild04.png)

| Kachel | Inhalt |
| --- | --- |
| Status | Anwesend (grüner Punkt) oder Abwesend, mit der letzten Buchung |
| Heute (netto) | heutige Arbeitszeit nach Pausenabzug; „läuft“, solange Sie eingestempelt sind |
| Diese Woche | Arbeitszeit plus Gutschriften (Urlaub, Krank) der laufenden Woche, darunter das Wochensoll |
| Dieser Monat | Ist des Monats, Soll bis heute und die Differenz |
| Gleitzeitsaldo | Ihr Stundenkonto seit Eintritt inklusive Übertrag; rot = Minusstunden |
| Urlaub | Resttage im Jahr; Anspruch, genommen und bereits geplant |

Fehlen Buchungen im aktuellen Monat, erscheint ein gelber Hinweis mit Link zu den Anträgen.

### 3.2 Meine Zeiten

Diese Seite zeigt einen Monat Tag für Tag. Mit ◀ und ▶ blättern Sie, über das Monatsfeld springen Sie direkt.

![Bild 5: Monatsansicht „Meine Zeiten“](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild05.png)

| Spalte | Bedeutung |
| --- | --- |
| Buchungen | ▶ = Kommen (grün), ■ = Gehen (orange), violett = von HR korrigiert oder per Antrag nachgetragen; Maus darüber zeigt die Begründung |
| Brutto | Zeit zwischen Kommen und Gehen |
| Pause | gestempelte Pausen (Lücken zwischen Gehen und Kommen) |
| Abzug | automatisch abgezogene Pause nach Arbeitszeitgesetz |
| Netto | Brutto minus Abzug = angerechnete Arbeitszeit |
| Soll | Tagessoll (Wochenstunden ÷ Arbeitstage); 0 an Feiertagen und freien Tagen |
| Diff. | Netto + Gutschrift − Soll; grün = Plus, rot = Minus |
| Bemerkung | Feiertag, Abwesenheit (Urlaub, Krank …) und Warnungen wie ⚠ „Gehen fehlt nach 07:52“ |

Wochenenden sind grau, Feiertage hellblau, der heutige Tag hat links einen blauen Strich. Die Kacheln über der Tabelle fassen den Monat zusammen; „Saldo zum Monatsende“ ist Ihr Stundenkonto am letzten Tag des Monats.

### 3.3 Zeiten exportieren

Der Export steht direkt über der Monatstabelle.

![Bild 6: Export-Leiste](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild06.png)

1. **Von** und **Bis** wählen (vorbelegt mit dem angezeigten Monat, höchstens 400 Tage).
2. **Format** wählen:
   - **PDF (Nachweis)**: Monatsnachweis im Querformat mit Summen, Saldo und Unterschriftsfeldern; zum Abheften oder Abzeichnen.
   - **Excel**: Stunden als Dezimalzahlen (8,50 = 8 h 30 min), zum Weiterrechnen.
   - **CSV**: Stunden als h:mm, Semikolon-getrennt; öffnet in Excel mit Umlauten.
3. **Exportieren** klicken, die Datei wird heruntergeladen.

**Drucken** druckt die Seite so, wie sie angezeigt wird, ohne Menü und Formulare.

### 3.4 Anträge stellen

Auf der Seite **Anträge** beantragen Sie fehlende Buchungen und Abwesenheiten. HR entscheidet darüber; erst nach der Genehmigung wird gebucht.

![Bild 7: Anträge stellen und Status verfolgen](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild07.png)

**Buchung nachtragen** (links), z. B. wenn Sie das Gehen vergessen haben:

1. Datum und Uhrzeit eingeben, Art **Kommen** oder **Gehen** wählen.
2. Begründung eintragen (Pflicht), **Antrag stellen** klicken.

**Urlaub / Abwesenheit** (rechts):

1. Von- und Bis-Datum wählen; Wochenenden und Feiertage werden automatisch ausgelassen.
2. Art wählen: Urlaub, Sonderurlaub, Berufsschule/Fortbildung oder Gleitzeit (Freizeitausgleich, geht vom Saldo ab).
3. Optional eine Bemerkung, dann **Antrag stellen**.

Krankmeldungen trägt HR ein. Unten in **Meine Anträge** sehen Sie den Status (offen, genehmigt, abgelehnt) mit Bearbeiter und Antwort. Offene Anträge können Sie mit **Zurückziehen** löschen.

### 3.5 Passwort und Sprache ändern

Oben rechts auf **Passwort** klicken, das aktuelle und zweimal das neue Passwort (mindestens 8 Zeichen) eingeben, **Speichern**. Passwort vergessen: HR oder Administrator setzt ein neues Startpasswort; beim nächsten Anmelden wählen Sie wieder ein eigenes.

Darunter legen Sie Ihre **Sprache** fest. „Wie Browser / Systemstandard“ entfernt die eigene Wahl wieder.

![Bild 8: Passwort und Sprache ändern](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild08.png)

### 3.6 Zeiten selbst erfassen (Rolle „Selbsterfassung“)

Mitarbeiter mit der Rolle **Mitarbeiter mit Selbsterfassung** haben zusätzlich den Menüpunkt **Erfassen**. Dort tragen sie ihre Zeiten selbst ein, ohne Antrag, z. B. im Außendienst, auf Montage oder im Homeoffice. Am Terminal stempeln können sie weiterhin ganz normal.

![Bild 8a: Zeiten erfassen](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild8a.png)

- **Jetzt stempeln** (nur für heute): optional eine Notiz eingeben und **Kommen** bzw. **Gehen** klicken. Die Uhrzeit kommt vom Server.
- **Nachtragen**: Tag mit ◀ ▶ oder dem Datumsfeld wählen, Uhrzeit, Art und Notiz eingeben, **Hinzufügen**. Tage in der Zukunft sind gesperrt.
- **Ändern oder löschen**: geht nur bei eigenen Einträgen, die noch nicht validiert sind.

Alle selbst erfassten Einträge zählen sofort in Tages-, Monatssumme und Saldo. Bis die Personalabteilung sie geprüft hat, sind sie gestrichelt als **nicht validiert** markiert, im Export mit „?“ hinter der Uhrzeit bzw. „nicht validiert“ in den Hinweisen. Lehnt HR einen Eintrag ab, verschwindet er aus der Berechnung; der Grund steht in der Tagesansicht der Personalabteilung und im Protokoll. Unten auf der Seite listet **Alle noch nicht validierten Einträge** alles auf, was noch offen ist.
