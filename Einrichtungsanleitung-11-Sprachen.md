## 11. Sprachen

tapGrid ist vollständig übersetzbar: Weboberfläche, Terminal (Touch und LCD), Exporte und diese Anleitungen. Mitgeliefert sind Deutsch und Englisch. Weitere Sprachen lassen sich ohne Programmierkenntnisse ergänzen, auch mit einem Online-Übersetzer.

### 11.1 Sprache einstellen

| Wo | Einstellung |
| --- | --- |
| Weboberfläche | Sprachauswahl unten auf jeder Seite oder unter **Passwort**; ohne eigene Wahl die Browsersprache, sonst die Standardsprache |
| Standardsprache | Weboberfläche → **Einstellungen → Standardsprache** |
| Terminal | folgt der Standardsprache des Servers; eigene Sprache mit `sprache = en` im Abschnitt `[terminal]` der `config.ini` |
| Exporte | in der Sprache der Person, die exportiert |

### 11.2 Wo die Texte stehen

Alle Texte liegen als Tabellen im Ordner `i18n/`: eine Zeile je Text, eine Spalte je Sprache. Die Dateien sind CSV (UTF-8, Semikolon) und lassen sich direkt mit Excel oder LibreOffice Calc öffnen und speichern.

| Datei | Inhalt |
| --- | --- |
| `i18n/texte.csv` | Weboberfläche, Terminal, LCD und Exporte; Spalten `schluessel`, `bereich`, `max`, `hinweis`, danach je Sprache eine Spalte |
| `i18n/anleitung_bedienung.csv` | Bedienungsanleitung, ein Absatz, Listenpunkt oder eine Tabellenzeile je Zeile |
| `i18n/anleitung_einrichtung.csv` | Einrichtungsanleitung |

Regeln für Übersetzungen:

- Text in geschweiften Klammern wie `{name}` oder `{n}` ist ein Platzhalter und bleibt unverändert; `\n` ist ein Zeilenumbruch.
- Spalte `max`: höchstens so viele Zeichen (das LCD 1602 hat 16 Zeichen je Zeile).
- Zeilen mit dem Bereich `format` sind Datums- und Zahlenformate wie `%d.%m.%Y`: nur Reihenfolge und Trennzeichen anpassen.
- In den Anleitungen bleiben Markdown-Zeichen erhalten: `**fett**`, `` `Code` `` und Links `[Text](Adresse)`; übersetzt wird nur der Text.
- Leere Zellen zeigen den deutschen Text.

### 11.3 Neue Sprache mit einem Online-Übersetzer

Beispiel Französisch. Auf einem PC mit Python 3 und `openpyxl` oder direkt auf dem Server im Projektordner:

1. Sprache anlegen: `python3 tools/sprachen.py neu fr "Français"`. Das fügt in allen Tabellen die Spalte `fr` hinzu.
2. Zu übersetzende Texte exportieren: `python3 tools/sprachen.py export fr`. Es entstehen `uebersetzung/fr.xlsx` (nur Spalte A mit den deutschen Texten, ohne Schlüssel) und `uebersetzung/fr.zuordnung.json`.
3. `fr.xlsx` bei einem Online-Übersetzer hochladen, z. B. DeepL (**Dateien übersetzen**) oder Google Übersetzer (**Dokumente**), Zielsprache wählen und die übersetzte Datei herunterladen. Zeilen dabei nicht umsortieren oder löschen.
4. Zurückholen: `python3 tools/sprachen.py import fr uebersetzung/fr_uebersetzt.xlsx`. Das Werkzeug schreibt die Texte in die Spalte `fr` und warnt, wenn ein Platzhalter verändert wurde.
5. Prüfen: `python3 tools/sprachen.py pruefen --ausfuehrlich`. Gemeldete Zellen (kaputte Platzhalter, zu lange LCD-Texte) in Excel von Hand korrigieren.
6. In `texte.csv` die Zeilen `format.*` für die Sprache anpassen, z. B. `%d/%m/%Y` und `,` als Dezimalzeichen.
7. Anleitungen erzeugen: `python3 tools/sprachen.py anleitungen`. Das schreibt `docs/anleitung/fr/`.
8. Weboberfläche neu starten (`sudo systemctl restart tapgrid-web`): „Français“ erscheint in der Sprachauswahl. Die neue Version auch auf die Terminals kopieren (8.2).

Befehle in den Codeblöcken der Anleitungen werden nicht maschinell übersetzt; sie erscheinen in der englischen Fassung, bis jemand die Zellen von Hand füllt. Kostenlose Online-Übersetzer begrenzen die Dateigröße; dann mit `--teil texte`, `--teil bedienung` und `--teil einrichtung` einzeln exportieren und importieren. Mit `python3 tools/sprachen.py liste` sehen Sie, wie vollständig jede Sprache ist.

### 11.4 Ohne Werkzeug: direkt in Excel

1. `i18n/texte.csv` mit Excel öffnen (Doppelklick genügt, Umlaute bleiben erhalten).
2. Rechts eine neue Spalte anlegen und in Zeile 1 den Sprachcode eintragen, z. B. `fr`.
3. Spalte `de` markieren, kopieren, in das Textfeld eines Online-Übersetzers einfügen, das Ergebnis kopieren und ab Zeile 2 in die neue Spalte einfügen. Bei sehr vielen Zeilen in Blöcken arbeiten.
4. In der Zeile `sprache.name` den Namen der Sprache eintragen (`Français`) und die Zeilen `format.*` anpassen.
5. Speichern als **CSV UTF-8 (durch Trennzeichen getrennt)**. tapGrid erkennt Semikolon und Komma als Trennzeichen.
6. `python3 tools/sprachen.py pruefen` ausführen.

Bei den Anleitungs-Tabellen geht es genauso; danach `python3 tools/sprachen.py anleitungen`.

### 11.5 Anleitungen, Bilder und PDFs

- Vorlage sind die deutschen Anleitungen in `docs/anleitung/de/`. Nach Änderungen dort `python3 tools/sprachen.py anleitungen` ausführen: Neue oder geänderte Absätze erscheinen in den Tabellen mit leerer Übersetzung, unveränderte behalten ihre Übersetzung.
- Bilder: Liegt ein Bild gleichen Namens in `docs/anleitung/bilder/<sprache>/`, wird es statt des deutschen verwendet. Screenshots der Weboberfläche und die Terminalbilder erzeugt `python3 tools/screenshots.py fr` mit Testdaten in der jeweiligen Sprache (braucht Playwright und Chrome, siehe Kopf der Datei).
- PDFs: `python3 tools/anleitungen_pdf.py` baut für jede Sprache beide Anleitungen nach `dist/anleitungen/`. Auf GitHub erledigt das der Workflow **Anleitungen als PDF** bei jeder Änderung unter `docs/anleitung/` oder `i18n/`.

### 11.6 Grenzen

- Das LCD 1602 kennt nur lateinische Buchstaben und deutsche Umlaute; Akzente werden weggelassen (é → e), andere Schriften erscheinen als „?“.
- Der PDF-Export nutzt die Schrift DejaVu Sans, wenn sie installiert ist (Paket `fonts-dejavu-core`, auf Raspberry Pi OS vorhanden). Damit gehen auch Griechisch und Kyrillisch; für Chinesisch, Japanisch oder Arabisch fehlt die Schrift.
- Feiertage und Pausenregeln folgen deutschem Recht, unabhängig von der Sprache.
