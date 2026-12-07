## 4. Personalabteilung (HR)

HR hat alle Funktionen der Mitarbeiter (für die eigenen Zeiten) und zusätzlich die Menüpunkte **Anwesenheit**, **Mitarbeiter**, **Anträge prüfen**, **Validierung**, **Mobil stempeln**, **Karten** und **Feiertage**. Administratoren kann HR nicht bearbeiten, und eigene Anträge kann HR nicht selbst genehmigen.

### 4.1 Übersicht

Unter den eigenen Kacheln steht der Bereich **Verwaltung** mit Zählern: wie viele Mitarbeiter gerade anwesend sind, wie viele Anträge offen sind, wie viele Einträge auf Validierung warten und wie viele unbekannte Karten am Terminal gelesen wurden. Ein Klick führt jeweils zur passenden Seite.

![Bild 9: Übersicht für HR mit Verwaltungszählern](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild09.png)

### 4.2 Anwesenheit

Die Liste zeigt alle aktiven Mitarbeiter mit Status (grüner Punkt = anwesend), letzter Buchung und einer heutigen Abwesenheit. Mit **aktualisieren** laden Sie den aktuellen Stand, etwa für eine Evakuierungsliste. Ein Klick auf den Namen öffnet dessen Zeiten.

![Bild 10: Anwesenheitsliste](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild10.png)

### 4.3 Mitarbeiter verwalten

**Mitarbeiter** listet alle Benutzer mit Personalnummer, Rolle, Karte, Wochensoll und aktuellem Saldo. Inaktive erscheinen grau.

![Bild 11: Mitarbeiterliste](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild11.png)

Neuen Mitarbeiter anlegen:

1. **+ Neuer Mitarbeiter** klicken.
2. Vorname, Nachname, Benutzername (Login) und ein Startpasswort (mindestens 8 Zeichen) eingeben. Der Mitarbeiter muss es bei der ersten Anmeldung ändern.
3. Rolle wählen: HR kann **Mitarbeiter**, **Mitarbeiter mit Selbsterfassung** oder **Personalabteilung** vergeben.
4. **Eintritt / Saldo-Start**: ab diesem Tag zählt das Soll.
5. **Sollstunden pro Woche**, **Urlaubstage pro Jahr** und **Arbeitstage** setzen. Das Tagessoll ist Wochenstunden ÷ Arbeitstage (z. B. 20 h an Mo–Mi = 6:40 pro Tag).
6. **Übertrag Gleitzeit**: Stunden aus einem alten System, z. B. `12,5` oder `-3`.
7. Optional eine **Sprache** wählen (sonst gilt der Systemstandard), Karte zuordnen (Abschnitt 4.4) und **Speichern**.

![Bild 12: Neuen Mitarbeiter anlegen, unten die zuletzt gelesenen unbekannten Karten](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild12.png)

Zum Bearbeiten in der Liste auf **bearbeiten** klicken. Ein neues Passwort setzen Sie, indem Sie es eintragen; leer lassen = unverändert. Wer **aktiv** abwählt, sperrt den Zugang und die Karte, die Zeiten bleiben erhalten.

### 4.4 Karten zuordnen

Neue Karten werden ohne Eintippen der Nummer eingelernt:

1. Die neue Karte einmal ans Terminal halten. Es zeigt rot „Karte unbekannt“ mit der UID.
2. In der Weboberfläche **Karten** öffnen. Die Karte steht unter **Unbekannte Karten** mit Uhrzeit und Terminal.
3. Mitarbeiter in der Auswahl wählen und **Zuordnen** klicken. Die nächste Buchung mit dieser Karte zählt sofort.

![Bild 13: Unbekannte und vergebene Karten](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild13.png)

Alternativ beim Anlegen oder Bearbeiten eines Mitarbeiters unten auf eine der zuletzt gelesenen Karten klicken; die UID wird ins Feld übernommen. **Verwerfen** entfernt versehentlich gelesene Fremdkarten aus der Liste. Verlorene Karte: beim Mitarbeiter das UID-Feld leeren und speichern, dann neue Karte zuordnen.

**USB-Leser am Schreibtisch:** Mit einem 13,56-MHz-USB-Leser, der wie eine Tastatur tippt, ins UID-Feld klicken und die Karte auflegen. Auch eine dezimale Nummer (z. B. `3569595041`) wird richtig umgerechnet; die Karte funktioniert danach an allen Terminals (Einrichtungsanleitung 15.5).

### 4.5 Zeiten anderer Mitarbeiter ansehen

In **Meine Zeiten** erscheint für HR rechts oben eine Auswahl aller Mitarbeiter. In jeder Zeile steht rechts **bearbeiten** für die Tageskorrektur. Zusätzlich gibt es den Knopf **Alle Mitarbeiter exportieren** (ein PDF mit einer Seite je Mitarbeiter, eine Excel-Datei mit einem Blatt je Mitarbeiter oder eine gemeinsame CSV) und eine Zeile zum Eintragen von Abwesenheiten.

![Bild 14: Monatsansicht eines Mitarbeiters aus Sicht von HR](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild14.png)

### 4.6 Buchungen korrigieren

Über **bearbeiten** in der Monatsansicht öffnen Sie einen einzelnen Tag. Oben stehen Netto, Soll und Differenz, darunter alle Buchungen.

![Bild 15: Tag bearbeiten – die ersetzte Buchung bleibt durchgestrichen sichtbar](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild15.png)

- **Ändern**: Uhrzeit oder Art anpassen, Grund eingeben, **Ändern** klicken.
- **Löschen**: Grund eingeben, **Löschen** klicken (z. B. bei einer Doppelbuchung).
- **Neue Buchung**: Uhrzeit, Art und Grund eingeben, **Hinzufügen**.

Der Grund ist immer Pflicht. Nichts wird überschrieben: Die ursprüngliche Buchung bleibt durchgestrichen mit „(ersetzt/gelöscht)“ stehen, die neue zeigt Quelle „korrektur“, den Grund und Ihren Namen. Jede Änderung steht außerdem im Protokoll. Mit ◀ und ▶ wechseln Sie zum Vor- oder Folgetag.

### 4.7 Abwesenheiten eintragen

- **Einzelner Tag**: in der Tagesansicht unten unter **Abwesenheit an diesem Tag** die Art wählen, ggf. **halber Tag** ankreuzen, **Speichern**. „– keine –“ entfernt die Abwesenheit.
- **Zeitraum**: in der Monatsansicht des Mitarbeiters in der Zeile **Abwesenheit von / bis** Daten und Art wählen, **Eintragen**. Wochenenden, freie Tage und Feiertage werden übersprungen; die Meldung nennt die Zahl der eingetragenen Arbeitstage.

| Art | Wirkung auf den Saldo |
| --- | --- |
| Urlaub | Tagessoll wird gutgeschrieben, zählt gegen den Urlaubsanspruch |
| Krank | Tagessoll wird gutgeschrieben |
| Sonderurlaub | Tagessoll wird gutgeschrieben |
| Berufsschule / Fortbildung | Tagessoll wird gutgeschrieben |
| Gleitzeit (Freizeitausgleich) | keine Gutschrift, der Tag geht vom Saldo ab |

### 4.8 Anträge prüfen

**Anträge prüfen** listet alle offenen Anträge mit Mitarbeiter, Inhalt und Begründung. Der Name führt zum betroffenen Monat, damit Sie den Antrag vorher prüfen können.

![Bild 16: Offene und zuletzt bearbeitete Anträge](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild16.png)

1. Optional eine Antwort eintragen (sieht der Mitarbeiter).
2. **Genehmigen**: Eine Buchung wird mit Quelle „antrag“ eingetragen, ein Urlaub für alle Arbeitstage des Zeitraums.
3. **Ablehnen**: Es wird nichts gebucht, der Mitarbeiter sieht Status und Antwort.

### 4.9 Feiertage

Gesetzliche Feiertage werden für das eingestellte Bundesland automatisch berechnet. Ergänzen Sie hier regionale Feiertage (z. B. Mariä Himmelfahrt in katholischen Gemeinden Bayerns), Betriebsurlaub oder halbe Tage wie Heiligabend und Silvester. An einem halben Feiertag gilt das halbe Tagessoll. Manuelle Einträge lassen sich mit **entfernen** löschen.

![Bild 17: Feiertage mit manuellen Einträgen für Heiligabend und Silvester](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild17.png)

### 4.10 Selbst erfasste Zeiten validieren

Unter **Validierung** stehen alle Einträge von Mitarbeitern mit Selbsterfassung, die noch niemand geprüft hat, je Mitarbeiter und Tag in einem Kasten. Darin sehen Sie alle Buchungen des Tages (offene gestrichelt), Notizen, Netto, Soll und Differenz. Die Zahl der offenen Einträge steht auch in der Übersicht unter **Zu validieren**.

![Bild 17a: Selbst erfasste Zeiten validieren](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild17a.png)

1. Mit **Monat** bei Bedarf die Umgebung prüfen (z. B. ob ein Gehen fehlt).
2. Häkchen bei den Einträgen setzen, die geprüft werden sollen (vorausgewählt: alle offenen des Tages).
3. **Markierte validieren**: Die Einträge werden normal, Ihr Name und die Uhrzeit werden gespeichert.
4. **Markierte ablehnen**: Grund eintragen (Pflicht), dann klicken. Die Einträge zählen nicht mehr, bleiben aber mit dem Grund nachvollziehbar.

Vier-Augen-Prinzip: Eigene Einträge und Einträge von Administratoren validiert immer eine andere Person; im Kasten steht dann ein Hinweis statt der Knöpfe. Aus demselben Grund kann HR die eigenen Buchungen unter **bearbeiten** nicht selbst korrigieren. Das übernimmt eine Kollegin, ein Kollege oder der Administrator.

Die Rolle **Mitarbeiter mit Selbsterfassung** vergeben Sie im Mitarbeiterformular unter **Rolle**.

### 4.11 Mobil stempeln: Handys koppeln und Stichprobe

Unter **Mobil stempeln** (nur sichtbar, wenn der Administrator es in den Einstellungen eingeschaltet hat) verwalten Sie die Handys der Mitarbeiter, die unterwegs stempeln.

![Bild 17b: Mobil stempeln – Kopplungscode, gekoppelte Handys und Stichprobe](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild17b.png)

**Handy koppeln:**

1. Unten Mitarbeiter wählen, eine Bezeichnung für das Handy eingeben (z. B. „Galaxy S24“) und **Kopplungscode erzeugen** klicken.
2. Der grüne Kasten zeigt den Code und die Adresse. Beides dem Mitarbeiter geben. Der Code gilt 24 Stunden und nur einmal; ein Mitarbeiter kann mehrere Handys haben.
3. Der Mitarbeiter koppelt im Firmen-WLAN (3.7). In der Liste steht dann **gekoppelt** mit Datum statt **wartet auf Kopplung**.

**Datei vom Handy importieren:** Hat ein Handy keine Verbindung zum Server, bringt der Mitarbeiter die Datei aus der App (3.7) z. B. per Mail mit. Datei wählen und **Importieren**. Der Server prüft die Signatur des Handys und jeder Buchung genauso wie bei der WLAN-Übertragung; die Meldung nennt, wie viele Buchungen neu übernommen wurden. Bereits übertragene Buchungen werden übersprungen, eine veränderte Datei wird abgewiesen. Jedes Einlesen steht im Protokoll.

**Adressen des Servers:** Darunter stehen alle Adressen, unter denen Handys den Server erreichen. Wechselt der Server das Netz (Notebook im Handy-Hotspot), kommt die neue Adresse automatisch dazu, und das Zertifikat wird binnen 30 Sekunden erneuert.

**Sperren:** Ein verlorenes, verkauftes oder ausgetauschtes Handy sofort **sperren**. Es kann dann nichts mehr übertragen, auch keine noch gespeicherten Buchungen. **Freigeben** hebt das auf (z. B. Handy wiedergefunden). Für ein neues Handy einen neuen Code erzeugen.

**Wie der Server prüft:** Jede Buchung ist auf dem Handy signiert und mit der vorigen verkettet. Beim Übertragen prüft der Server Signatur, Lückenlosigkeit, ob die Handyuhr verstellt wurde, ob die Zeit vor der letzten Übertragung oder in der Zukunft liegt oder zu alt ist, ob Kommen und Gehen sich abwechseln und ob ein Arbeitsblock ungewöhnlich lang ist (Grenzen in den Einstellungen, 5.3).

- **Unauffällige Buchungen** zählen sofort und stehen hier unter **Mobile Buchungen – Stichprobe** mit dem Status **neu**.
- **Auffällige Buchungen** zählen ebenfalls, stehen aber zusätzlich als **nicht validiert** unter **Validierung** (4.10). Der Grund steht in der Notiz, z. B. „mobil gebucht: Uhr des Handys wurde verstellt“. Mit der Maus über **zur Prüfung** sehen Sie ihn auch hier.

**Stichprobe:** Die Liste zeigt je Buchung **Ortszeit** mit Ort und UTC-Abstand (z. B. „Shanghai (UTC+8)“) und daneben die **Zeit am Firmensitz**. Ein Klick auf den Namen öffnet den Tag zum Korrigieren. Geprüfte Buchungen anhaken und **Markierte als angesehen** klicken; mit **alle anzeigen** sehen Sie auch die bereits angesehenen. Wie viele Sie ansehen, legt Ihr Betrieb fest – z. B. jede Woche ein paar Tage je Mitarbeiter, dazu alle Tage mit Auffälligkeiten.

**Zeitzonen:** Arbeitstag und Uhrzeit richten sich nach der Ortszeit am Einsatzort; Dauer, Pausen und Saldo werden in UTC gerechnet und stimmen daher auch über Zeitzonenwechsel hinweg. In der Tagesansicht (4.6) steht bei mobilen Buchungen der Ort dabei, im Export (CSV, Excel, PDF) unter Hinweise bzw. Bemerkung „Ortszeit Shanghai (UTC+8)“.

### 4.12 Aufträge verwalten und auswerten

Der Menüpunkt **Aufträge** erscheint, sobald der Administrator „Stunden Aufträgen zuordnen“ eingeschaltet hat (5.3).

![Bild 26: Aufträge anlegen, importieren und abschließen](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild26.png)

**Anlegen:** Auftragsnummer, Bezeichnung und Kunde eintragen und **Hinzufügen**. Die Nummer muss eindeutig sein; Bezeichnung und Kunde können Sie in der Liste jederzeit ändern und mit **Speichern** übernehmen.

**Import aus dem ERP oder einer Tabelle:** Eine CSV-Datei wählen und **Importieren**. tapGrid erkennt Semikolon, Komma oder Tab, Umlaute in UTF-8 oder Windows-Kodierung (Excel „CSV (Trennzeichen-getrennt)“) und übliche Spaltennamen in der Kopfzeile:

| Feld | erkannte Spaltennamen (Beispiele) |
| --- | --- |
| Auftragsnummer (Pflicht) | Auftragsnummer, Auftragsnr, Nummer, Projekt, Order, Number |
| Bezeichnung | Bezeichnung, Beschreibung, Titel, Name, Description |
| Kunde | Kunde, Kundenname, Customer |
| Status | Status, Aktiv, Offen – „abgeschlossen“, „erledigt“, „closed“ oder „0“ schließt den Auftrag |

Ohne erkennbare Kopfzeile gilt die Reihenfolge Nummer, Bezeichnung, Kunde. Neue Nummern werden angelegt, vorhandene aktualisiert; gelöscht wird nichts. Die Meldung nach dem Import nennt, wie viele Aufträge neu, geändert oder unverändert sind, und welche Zeilen keine Nummer hatten. Den Import können Sie beliebig oft wiederholen, z. B. jede Woche mit dem aktuellen Export aus der Warenwirtschaft.

**Abschließen:** Fertige Aufträge mit **Abschließen** aus der Auswahlliste der Mitarbeiter nehmen. Die bereits zugeordneten Stunden bleiben erhalten; **Wieder öffnen** macht das rückgängig.

**Mit dem Handy gestempelte Aufträge:** Wählt ein Mitarbeiter beim Kommen einen Auftrag (3.7), erscheint der Block bis zum Gehen automatisch als Zeile **⏱ gestempelt** auf der Tagesseite und in der Auswertung. Wird die Buchung korrigiert oder abgelehnt, rechnet tapGrid die Zeile neu. Ist die Auftragsnummer am Server unbekannt (z. B. inzwischen gelöscht), wird die Buchung ohne Auftrag übernommen und trägt einen Hinweis.

**Stunden anderer Mitarbeiter verteilen:** In der Monatsansicht eines Mitarbeiters (4.5) auf **Tag** klicken – dieselbe Seite wie in 3.8, hier auch zum Markieren eines Montageeinsatzes, wenn Mitarbeiter das nicht selbst dürfen.

![Bild 27: Auswertung je Auftrag und Mitarbeiter](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild27.png)

**Auswertung:** **Auswertung** oben rechts oder ein Klick auf eine Auftragsnummer. Zeitraum, Auftrag und Mitarbeiter wählen, dann **Anzeigen**. Links stehen die Stunden je Auftrag mit der Zahl der beteiligten Personen, rechts je Mitarbeiter, darunter jede einzelne Zuordnung mit Notiz; ein Klick auf das Datum öffnet den Tag. **Excel** liefert ein Blatt mit allen Zuordnungen (Stunden dezimal, zum Weiterrechnen) und ein Blatt mit den Summen je Auftrag, **CSV** dieselben Zeilen für die Nachkalkulation oder Rechnungsstellung im ERP.
