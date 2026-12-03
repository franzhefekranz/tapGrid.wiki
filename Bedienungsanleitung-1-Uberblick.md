## 1. Überblick

tapGrid besteht aus zwei Teilen: dem **Terminal** am Eingang, an dem Sie mit Ihrer Karte stempeln, und der **Weboberfläche**, in der Sie Ihre Zeiten ansehen, exportieren und Anträge stellen. Beide greifen auf dieselben Daten zu; eine Buchung am Terminal ist sofort im Web sichtbar.

### Rollen

Jeder Benutzer hat genau eine Rolle. Höhere Rollen können alles, was die darunterliegenden können.

| Rolle | Wer | Darf zusätzlich |
| --- | --- | --- |
| Mitarbeiter | alle Beschäftigten | eigene Zeiten, Summen, Saldo und Urlaub ansehen und exportieren; Korrektur- und Urlaubsanträge stellen |
| Mitarbeiter mit Selbsterfassung | Außendienst, Homeoffice, Montage | eigene Kommen-/Gehen-Zeiten direkt eingeben, ohne Antrag; die Einträge zählen sofort, bis HR sie validiert hat, sind sie als „nicht validiert“ markiert |
| Personalabteilung (HR) | Personal, Teamleitung | alle Mitarbeiter (außer Administratoren) verwalten, Karten zuordnen, Buchungen korrigieren, selbst erfasste Zeiten validieren, Abwesenheiten und Feiertage pflegen, Anträge entscheiden, Anwesenheit sehen, Sammelexport |
| Administrator | IT / Geschäftsführung | Rollen HR und Admin vergeben, Administratoren bearbeiten, Mitarbeiter deaktivieren, Terminals verwalten, Einstellungen, Protokoll, Datensicherung |

### Anmelden

1. Im Browser die Adresse des Terminals öffnen, z. B. `https://tapgrid.local` oder `https://<IP-Adresse>` (bei der Verwaltung erfragen).
2. Benutzername und Passwort eingeben, **Anmelden** klicken.
3. Bei der ersten Anmeldung verlangt das System ein eigenes Passwort (mindestens 8 Zeichen).

Die Verbindung ist verschlüsselt (HTTPS). Meldet der Browser beim ersten Aufruf „Verbindung nicht privat“, hat die IT das Stammzertifikat von tapGrid auf diesem PC noch nicht eingerichtet. Bitte dann nicht einfach bestätigen, sondern die IT informieren.

Nach 30 Minuten ohne Aktivität werden Sie automatisch abgemeldet. Nach drei falschen Passwörtern wird die Anmeldung kurz gesperrt; die Wartezeit steigt mit jedem weiteren Fehlversuch (höchstens 5 Minuten).

![Bild 1: Anmeldeseite](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild01.png)

### Sprache

Ganz unten auf jeder Seite stehen die verfügbaren Sprachen, z. B. „Deutsch · English“. Ein Klick schaltet die Weboberfläche um; angemeldete Benutzer behalten die Wahl dauerhaft. Ohne eigene Wahl richtet sich tapGrid nach der Spracheinstellung des Browsers und sonst nach der Standardsprache, die der Administrator festlegt. Exporte (PDF, Excel, CSV) erscheinen in der gewählten Sprache, auch Datumsformat und Dezimalzeichen passen sich an. Die Sprache der Terminals stellt der Administrator ein (Abschnitt 5.3).
