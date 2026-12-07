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
| Bemerkung | Feiertag, Abwesenheit (Urlaub, Krank …), 🔧 Montage, Warnungen wie ⚠ „Gehen fehlt nach 07:52“ und – wenn Aufträge eingeschaltet sind – „Aufträge 8,00 von 8,50“ (rot, solange noch Zeit unverteilt ist) |
| Tag | öffnet die Tagesseite: Montageeinsatz markieren und Stunden auf Aufträge verteilen (3.8) |

Wochenenden sind grau, Feiertage hellblau, der heutige Tag hat links einen blauen Strich. Die Kacheln über der Tabelle fassen den Monat zusammen; „Saldo zum Monatsende“ ist Ihr Stundenkonto am letzten Tag des Monats.

### 3.3 Zeiten exportieren

Der Export steht direkt über der Monatstabelle.

![Bild 6: Export-Leiste](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild06.png)

1. **Von** und **Bis** wählen (vorbelegt mit dem angezeigten Monat, höchstens 400 Tage).
2. **Format** wählen:
   - **PDF (Nachweis)**: Monatsnachweis im Querformat mit Summen, Saldo und Unterschriftsfeldern; zum Abheften oder Abzeichnen.
   - **Excel**: Stunden als Dezimalzahlen (8,50 = 8 h 30 min), zum Weiterrechnen.
   - **CSV**: Stunden im eingestellten Format (Standard dezimal, z. B. 7,75) plus eine Spalte Netto dezimal, Semikolon-getrennt; öffnet in Excel mit Umlauten.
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

### 3.7 Mit dem Handy stempeln (Außendienst, Homeoffice, Montage)

Wenn die Personalabteilung es für Sie eingerichtet hat, stempeln Sie unterwegs mit dem Handy. Das Handy braucht dafür **kein Internet**: Jede Buchung wird auf dem Handy gespeichert und übertragen, sobald es wieder im **Firmen-WLAN** ist. Von außen besteht keine Verbindung zum Server.

**Einmal einrichten (im Firmen-WLAN):**

1. Die IT installiert das Firmenzertifikat auf dem Handy (siehe Einrichtungsanleitung, Kapitel 14). Ohne Zertifikat meldet die Seite „braucht eine sichere Verbindung“.
2. Von der Personalabteilung bekommen Sie einen **Kopplungscode** (8 Zeichen, 24 Stunden gültig) und die Adresse, z. B. `https://192.168.178.50/mobil/`.
3. Die Adresse öffnen – Android: in **Chrome**, iPhone: in **Safari** – den Code eingeben und **Koppeln** tippen. Oben erscheint „Gekoppelt für …“ mit Ihrem Namen.
4. Die Seite zum Startbildschirm hinzufügen (Chrome: ⋮ → **Zum Startbildschirm hinzufügen**; Safari: Teilen □↑ → **Zum Home-Bildschirm**). Dann öffnet sie sich wie eine App, auch ohne Netz.

<img src="https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild22.png" alt="Bild 8b: Handy koppeln" width="40%">

<img src="https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild23.png" alt="Bild 8c: Gestempelt und übertragen" width="30%">

**Stempeln:** App öffnen und **Kommen** bzw. **Gehen** tippen. „Nächste Buchung“ zeigt, was als Nächstes dran ist. Es gibt drei Wege:

- **Knopf** in der App, wie oben.
- **NFC-Tag (Android):** **NFC-Tag lesen** tippen, dann den Tag (z. B. Ihre Firmenkarte) ans Handy halten. Kommen und Gehen wechseln sich ab.
- **Tag, der die App öffnet (Android und iPhone):** Mit **Tag beschreiben** (Android) wird ein NFC-Aufkleber so beschrieben, dass Antippen die App öffnet und sofort bucht. Auf dem iPhone richtet die IT dafür einen Kurzbefehl ein (Kapitel 14).

**Auftrag wählen** (wenn Ihr Betrieb Aufträge eingeschaltet hat): Vor **Kommen** einen Auftrag aus der Liste wählen. Die Zeit bis zum nächsten **Gehen** wird diesem Auftrag gutgeschrieben; unter dem Knopf steht, welcher Auftrag gerade läuft. Wechseln Sie beim selben Kunden zu einem anderen Auftrag, neuen Auftrag wählen und **Auftrag wechseln** tippen – das bucht Gehen und sofort wieder Kommen. Sie können beliebig oft am Tag kommen und gehen. Die Auswahl ist freiwillig: Zeit ohne Auftrag verteilen Sie später auf der Tagesseite (3.8). Die Liste kommt bei jeder Übertragung neu vom Server und steht daher auch ohne Netz bereit.

Jede Buchung wird mit der **Ortszeit** gespeichert. Auf einer Montage in Shanghai steht im Zeitnachweis also 07:30 Ortszeit, nicht 00:30 deutscher Zeit; die Dauer wird trotzdem richtig berechnet, auch wenn Sie unterwegs die Zeitzone wechseln. In **Meine Zeiten** sind solche Buchungen mit 🌐 markiert.

**Ohne Netz:** Die Buchung erscheint unter **noch nicht übertragen**. Zurück im Firmen-WLAN die App einmal öffnen (oder **Jetzt übertragen** tippen); danach steht die Zahl wieder auf 0 und **heute** und **Saldo** sind aktuell. Während die App offen ist, versucht sie es jede Minute selbst. Antwortet die gewohnte Adresse nicht, probiert die App alle Adressen, die der Server zuletzt genannt hat, und die von Hand eingetragenen (**Weitere Adresse des Servers**, z. B. die IP-Adresse eines Notebooks im Handy-Hotspot – sie steht in tapGrid unter **Mobil stempeln**).

**Als Datei übertragen:** Gibt es kein gemeinsames Netz mit dem Server, tippen Sie **Als Datei übertragen**. Die App erzeugt eine signierte Datei mit allen noch nicht übertragenen Buchungen und bietet sie zum Teilen an (Mail, Messenger, Cloud) oder speichert sie als Download. HR oder Sie selbst lesen sie unter **Mobil stempeln → Datei vom Handy importieren** ein (4.11). Die Buchungen bleiben auf dem Handy, bis sie per WLAN bestätigt sind oder Sie nach dem Einlesen **Exportierte löschen** tippen; doppelt eingelesene oder zusätzlich per WLAN übertragene Buchungen erkennt der Server und übernimmt sie nur einmal.

<img src="https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild24.png" alt="Bild 8d: Gebucht ohne Netz – die Buchung wartet auf dem Handy" width="30%">

**Bitte beachten:**

- **Browserdaten der Seite nicht löschen** und die App nicht deinstallieren, solange noch etwas „nicht übertragen“ ist – sonst sind diese Buchungen verloren und müssen per Antrag nachgetragen werden.
- **Uhrzeit des Handys nicht von Hand verstellen.** Automatische Uhrzeit und Zeitzone eingeschaltet lassen; der Server erkennt verstellte Uhren, und die Buchungen gehen dann zur Prüfung an HR.
- **iPhone:** die App mindestens einmal pro Woche öffnen bzw. vom Home-Bildschirm aus benutzen, sonst darf Safari ihre Daten löschen.
- **Handy verloren oder neu:** sofort HR Bescheid geben. HR sperrt das alte Handy und gibt Ihnen einen neuen Kopplungscode. Buchungen, die noch auf dem alten Handy lagen, tragen Sie per Antrag nach.
- Mobil gebuchte Zeiten zählen sofort. Die Personalabteilung sieht sie sich stichprobenartig an; Auffälliges (z. B. verstellte Uhr) steht als **nicht validiert** zur Prüfung.

### 3.8 Montageeinsatz und Stunden auf Aufträge verteilen

In der Monatsansicht (3.2) führt der Link **Tag** am Ende jeder Zeile zur Tagesseite. Dort tragen Sie zwei Dinge nach, die das Terminal nicht wissen kann:

![Bild 25: Tagesseite mit Montageeinsatz und Stunden je Auftrag](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild25.png)

**Montageeinsatz:** Haken setzen und **Speichern**, wenn Sie an diesem Tag auf Montage oder im Außendienst waren. Dann wird keine Pause automatisch abgezogen; es zählt die Zeit zwischen Kommen und Gehen abzüglich der gestempelten Pausen. Die Pausenpflicht nach dem Arbeitszeitgesetz gilt auch auf Montage – machen Sie Ihre Pausen und stempeln Sie sie, oder halten Sie sich an die Absprache mit Ihrem Betrieb. Ob Sie den Haken selbst setzen dürfen, legt der Administrator fest (5.3); sonst markiert HR den Tag. Jede Änderung steht im Protokoll, HR kann die Markierung jederzeit zurücknehmen.

**Stunden je Auftrag** (nur wenn Ihr Betrieb das eingeschaltet hat): Auftrag aus der Liste wählen, Dauer eintragen und **Hinzufügen**. Die Dauer geht als `2:30` oder `2,5` (Stunden). Einen Tag können Sie auf beliebig viele Aufträge verteilen; die Kachel oben zeigt, wie viel noch offen ist. Ist noch nichts verteilt, steht die ganze Nettozeit schon im Feld. Eine falsche Zeile löschen Sie mit **Löschen** und tragen sie neu ein.

- Die Zuordnung ändert weder Ihre Buchungen noch Ihren Saldo; sie zeigt nur, wofür die Zeit verwendet wurde.
- Stunden lassen sich für heute und vergangene Tage eintragen, nicht im Voraus.
- In der Liste stehen nur offene Aufträge. Fehlt ein Auftrag, wenden Sie sich an die Personalabteilung.
- Zeilen mit **⏱ gestempelt** stammen aus Blöcken, die Sie mit dem Handy bei einem Auftrag gestempelt haben (3.7). Sie werden aus den Buchungen berechnet und ändern sich mit ihnen; zum Ändern korrigieren Sie die Buchung, nicht die Zeile.
- Wer mehr verteilt, als er gearbeitet hat, sieht einen roten Hinweis; gespeichert wird trotzdem, damit nichts verloren geht. Bitte prüfen, ob eine Buchung fehlt.
