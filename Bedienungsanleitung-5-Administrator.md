## 5. Administrator

Der Administrator darf alles, was HR darf, und hat zusätzlich die Menüpunkte **Einstellungen**, **Terminals** und **Protokoll**. Legen Sie mindestens zwei Administratoren an, damit der Zugang nicht an einer Person hängt.

### 5.1 Rollen vergeben und Administratoren verwalten

Im Mitarbeiterformular stehen dem Administrator alle Rollen zur Auswahl, also auch **Administrator**. Er kann außerdem andere Administratoren bearbeiten und ihr Passwort zurücksetzen. Die eigene Rolle lässt sich nicht ändern, damit sich niemand versehentlich aussperrt.

![Bild 18: Mitarbeiter bearbeiten als Administrator, die Rollenauswahl enthält zusätzlich „Administrator“](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild18.png)

### 5.2 Mitarbeiter deaktivieren

In der Mitarbeiterliste steht für Administratoren hinter jedem aktiven Mitarbeiter **deaktivieren**. Nach einer Bestätigung wird der Zugang gesperrt und die Karte freigegeben, sodass sie neu vergeben werden kann. Die Zeitdaten werden nicht gelöscht, weil Arbeitszeitnachweise aufbewahrt werden müssen (mindestens 2 Jahre).

![Bild 19: Mitarbeiterliste mit „deaktivieren“](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild19.png)

### 5.3 Einstellungen

![Bild 20: Einstellungen und Datensicherung](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild20.png)

| Einstellung | Wirkung |
| --- | --- |
| Firmenname | erscheint im Kopf der Weboberfläche, im PDF-Nachweis und am Terminal |
| Bundesland | bestimmt die automatisch berechneten Feiertage |
| Standardsprache | Sprache der Terminals, der Exporte und der Weboberfläche für Benutzer ohne eigene Wahl |
| Begrüßung am Terminal | Text im blauen Hinweis des Ruhebildschirms; leer lassen, dann zeigt jedes Terminal „Bitte Karte vorhalten“ in seiner Sprache |
| Stunden anzeigen als | Dezimalzahl (Standard, 7,75 h = 7 Stunden 45 Minuten) oder Stunden:Minuten (7:45 h); gilt für Weboberfläche, Exporte, Terminals und Handys. Uhrzeiten werden immer als 07:42 angezeigt |
| „Kommen“ ohne „Gehen“ gilt nach … Stunden als vergessen | Standard 16; bei Nachtschichten länger als 16 h entsprechend erhöhen |
| Gesetzliche Pausen automatisch abziehen | an: Abzug nach § 4 ArbZG; aus: es zählen nur gestempelte Pausen |
| Mitarbeiter dürfen eigene Tage als Montageeinsatz markieren | an (Standard): jeder markiert seine Tage selbst (3.8); aus: nur HR |
| Stunden Aufträgen zuordnen | schaltet den Menüpunkt **Aufträge** (4.12) und die Stundenverteilung auf der Tagesseite (3.8) frei |
| Mobil stempeln mit dem Handy erlauben | schaltet Menüpunkt **Mobil stempeln** und die Handy-Seite `/mobil/` frei (4.11); aus: Handys können weder koppeln noch übertragen |
| Einzelplatz | für Selbstständige mit einem einzigen Benutzer (Einrichtungsanleitung 0.6): blendet Anträge, Anwesenheit, Karten und Terminals aus und erlaubt, eigene Buchungen selbst zu validieren. In Firmen ausgeschaltet lassen – dort gilt das Vier-Augen-Prinzip |
| Mobile Buchungen älter als … Tage zur Prüfung | Standard 30; ältere Buchungen werden übernommen, aber als nicht validiert markiert |
| Arbeitsblöcke länger als … Stunden zur Prüfung | Standard 14; längere Blöcke zwischen Kommen und Gehen gehen zur Prüfung |

Firmenname, Begrüßung und Sprache übernehmen die Terminals spätestens nach einer Minute. Ein einzelnes Terminal kann eine eigene Sprache haben (Eintrag `sprache` in seiner `config.ini`, siehe Einrichtungsanleitung). Wie weitere Sprachen hinzukommen, beschreibt die Einrichtungsanleitung im Kapitel „Sprachen“.

### 5.4 Datensicherung

Unter **Einstellungen → Backup herunterladen** erhalten Sie eine vollständige Kopie der Datenbank als `.db`-Datei, auch während am Terminal gestempelt wird. Empfehlung: einmal pro Woche sichern und außerhalb des Pi aufbewahren. Zum Wiederherstellen ersetzt die IT die Datenbankdatei auf dem Pi bei gestopptem Dienst.

### 5.5 Protokoll

**Protokoll** zeigt die letzten 500 Aktionen mit Zeit, Benutzer und Details: Anmeldungen, Exporte, angelegte und geänderte Mitarbeiter (mit Liste der geänderten Felder), Buchungskorrekturen mit altem und neuem Wert und Grund, Abwesenheiten, Kartenzuordnungen, Antragsentscheidungen, Einstellungen und Backups.

![Bild 21: Protokoll](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild21.png)

### 5.6 Terminals verwalten

Neben dem Terminal am Server können beliebig viele weitere Terminals buchen. Jedes meldet sich mit einem eigenen Zugangsschlüssel (Token) beim Server an. Unter **Terminals** sehen Sie alle Terminals mit Status: **online** heißt, das Terminal hat sich in den letzten 3 Minuten gemeldet. Außerdem stehen dort Zeitpunkt der letzten Meldung, IP-Adresse und Softwareversion.

![Bild 21a: Terminals, direkt nach dem Anlegen eines neuen Terminals](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild21a.png)

Neues Terminal anlegen:

1. Unten einen Namen eingeben (z. B. „Werkstatt“), **Anlegen** klicken.
2. Der gelbe Kasten zeigt die fertigen Zeilen für die `config.ini` des Terminals mit Serveradresse und Token. **Jetzt kopieren**: Das Token wird nur dieses eine Mal angezeigt.
3. Die IT trägt die Zeilen am Terminal ein (siehe Einrichtungsanleitung). Nach dem Start erscheint es hier als online.

- **Sperren**: Das Terminal kann sofort nicht mehr buchen, z. B. bei Diebstahl oder Außerbetriebnahme. **Freigeben** hebt das auf.
- **Neues Token**: erzeugt einen neuen Schlüssel, der alte wird sofort ungültig. Danach muss die `config.ini` am Terminal angepasst werden.

In den **Einstellungen** gilt die neue **Sperrzeit gleiche Karte** für alle Terminals (Standard 60 Sekunden).
