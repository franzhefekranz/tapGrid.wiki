## 2. Terminal: Stempeln

Zum Stempeln halten Sie Ihre Karte oder Ihren Schlüsselanhänger flach auf das Kartensymbol unter dem Bildschirm, bis der Ton kommt (unter 1 Sekunde). Das Terminal entscheidet selbst: Die erste Buchung ist **Kommen**, die nächste **Gehen**, dann wieder Kommen usw. Eine Taste zum Auswählen gibt es nicht.

Im Ruhezustand zeigt das Terminal Uhrzeit, Datum und den Hinweis „Bitte Karte vorhalten“. Die Pfeile zeigen nach unten zum Kartensymbol.

![Bild 2: Terminal im Ruhezustand](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild02.png)

Nach dem Vorhalten erscheint für etwa 5 Sekunden eine farbige Meldung mit Ihrem Namen, der gebuchten Uhrzeit, Ihrer Arbeitszeit von heute und Ihrem Gleitzeitsaldo. Tippen auf den Bildschirm schließt die Meldung sofort.

![Bild 3: Meldungen am Terminal (Kommen, Gehen, Schon gebucht, Karte unbekannt)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild03.png)

| Farbe | Bild | Meldung | Ton | LED | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| Grün | Pfeil hinein in die offene Tür | KOMMEN 07:42 | 1 kurzer Piep | grün leuchtet | Arbeitsbeginn gebucht |
| Blau | Pfeil weg von der geschlossenen Tür | GEHEN 16:31 | 2 kurze Pieps | grün blinkt 2× | Arbeitsende gebucht |
| Gelb | Uhr | Schon gebucht | 1 leiser Piep | grün flackert | Karte innerhalb von 60 Sekunden erneut vorgehalten; nichts wurde gebucht |
| Orange | WLAN durchgestrichen | Gespeichert | 1 leiser Piep | grün flackert | Server nicht erreichbar, Buchung wird nachgereicht (siehe unten) |
| Rot | Karte mit Fragezeichen | Karte unbekannt | langer Ton | rot leuchtet | Karte ist niemandem zugeordnet; bei HR melden und die angezeigte UID nennen |
| Rot | Karte mit X | Karte gesperrt | langer Ton | rot leuchtet | Karte wurde gesperrt; bei HR melden |
| Rot | Warndreieck | Fehler | langer Ton | rot leuchtet | anderer Fehler, der Text nennt den Grund |

Die Bilder erscheinen auf dem Touch-Bildschirm und dem Farbdisplay gleich, damit man die Meldung auch ohne Lesen auf einen Blick erkennt. Das zweizeilige LCD zeigt nur Text.

### Pausen

Für eine Pause stempeln Sie **Gehen** und danach wieder **Kommen**. Gestempelte Pausen werden angerechnet. Wer nicht stempelt, bekommt die gesetzliche Pause automatisch abgezogen: über 6 Stunden 30 Minuten, über 9 Stunden 45 Minuten (§ 4 Arbeitszeitgesetz). Bereits gestempelte Pausen zählen dabei mit. An Tagen, die als **Montageeinsatz** markiert sind, wird keine Pause automatisch abgezogen (3.8).

### Stempeln vergessen

Haben Sie morgens oder abends nicht gestempelt, beantragen Sie die fehlende Buchung in der Weboberfläche unter **Anträge** (Abschnitt 3.4). Ein „Kommen“ ohne „Gehen“, das älter als 16 Stunden ist, gilt als vergessen: Die nächste Karte bucht dann wieder „Kommen“, und der Vortag wird mit ⚠ „Gehen fehlt“ markiert.

### Hinweise für die Verwaltung

- Terminal neu starten: 5× schnell in die linke obere Ecke des Bildschirms tippen; es startet nach 3 Sekunden neu. Zum Anhalten für Wartung siehe Einrichtungsanleitung 7.3.
- Zeile unten im Ruhebildschirm: Zustand des Kartenlesers (z. B. „RFID-Leser bereit“ oder eine Fehlermeldung).

### Server nicht erreichbar

Weitere Terminals (z. B. in Werkstatt oder Lager) buchen über das Netzwerk beim zentralen Server. Ist die Verbindung kurz unterbrochen, zeigt das Terminal eine orange Meldung „GESPEICHERT“: Die Buchung wird zwischengespeichert und automatisch nachgereicht, sobald der Server wieder erreichbar ist. Ob es „Kommen“ oder „Gehen“ wird, entscheidet dann der Server. In der Monatsansicht erscheint die Buchung violett mit dem Hinweis „offline nachgereicht“.

![Bild 3a: Terminal ohne Serververbindung](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild3a.png)

Solange die Verbindung fehlt, steht im Ruhebildschirm unten „Server NICHT erreichbar“. Bitte bei längeren Störungen die IT informieren: Zwischengespeicherte Buchungen gehen bei einem Stromausfall des Terminals verloren und müssen dann per Antrag nachgetragen werden.

### Terminal mit zweizeiligem Display (LCD 1602)

Manche Terminals haben statt des Touch-Bildschirms ein kleines zweizeiliges Display. Bedienung, Farben der LEDs und Töne sind gleich. Nach dem Vorhalten der Karte zeigt das Display zwei Seiten nacheinander (je 2,5 Sekunden): zuerst Art, Uhrzeit und Name, dann die Arbeitszeit von heute und den Saldo.

![Bild 3b: Anzeigen am LCD-Terminal](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/de/bild3b.png)
