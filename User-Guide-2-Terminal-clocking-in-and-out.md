## 2. Terminal: clocking in and out

To clock in or out, hold your card or key fob flat against the card symbol below the screen until you hear the tone (less than 1 second). The terminal decides by itself: the first entry is **clock in**, the next one **clock out**, then clock in again, and so on. There is no button to choose.

When idle, the terminal shows the time, the date and the hint “Please hold your card here”. The arrows point down to the card symbol.

![Figure 2: Terminal when idle](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild02.png)

After holding the card, a coloured message appears for about 5 seconds with your name, the recorded time, your working time today and your flexitime balance. Tapping the screen closes the message immediately.

![Figure 3: Messages on the terminal (clock in, clock out, already recorded, unknown card)](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild03.png)

| Colour | Picture | Message | Sound | LED | Meaning |
| --- | --- | --- | --- | --- | --- |
| Green | Arrow into the open door | IN 07:42 | 1 short beep | green on | Start of work booked |
| Blue | Arrow away from the closed door | OUT 16:31 | 2 short beeps | green flashes 2× | End of work booked |
| Yellow | Clock | Already booked | 1 soft beep | green flickers | Card presented again within 60 seconds; nothing was booked |
| Orange | Wi-Fi crossed out | Saved | 1 soft beep | green flickers | Server not reachable, booking will be sent later (see below) |
| Red | Card with question mark | Unknown card | long tone | red on | Card is not assigned to anyone; report to HR and quote the UID shown |
| Red | Card with X | Card blocked | long tone | red on | Card has been blocked; report to HR |
| Red | Warning triangle | Error | long tone | red on | other error, the text states the reason |

The pictures look the same on the touch screen and the colour display, so the message can be recognised at a glance without reading. The two-line LCD shows text only.

### Breaks

For a break, clock **Clock out** and then **Clock in** again. Clocked breaks are counted. If you do not clock, the statutory break is deducted automatically: 30 minutes over 6 hours, 45 minutes over 9 hours (§ 4 German Working Hours Act). Breaks you have already clocked count towards this. On days marked as an **installation job**, no break is deducted automatically (3.8).

### Forgot to clock

If you did not clock in the morning or in the evening, request the missing entry in the web interface under **Requests** (section 3.4). A “clock in” without “clock out” that is older than 16 hours counts as forgotten: the next card then records “clock in” again, and the previous day is marked with ⚠ “Clock-out missing”.

### Notes for the administration

- Restart the terminal: tap the top left corner of the screen 5 times quickly; it restarts after 3 seconds. To stop it for maintenance, see the setup guide, section 7.3.
- Line at the bottom of the idle screen: state of the card reader (e.g. “RFID reader ready” or an error message).

### Server not reachable

Further terminals (e.g. in the workshop or warehouse) book via the network at the central server. If the connection is briefly interrupted, the terminal shows an orange “SAVED” message: the booking is buffered and submitted automatically as soon as the server is reachable again. Whether it becomes “clock in” or “clock out” is then decided by the server. In the monthly view the booking appears in purple with the note “submitted after being offline”.

![Figure 3a: Terminal without server connection](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild3a.png)

As long as the connection is missing, the idle screen shows “Server NOT reachable” at the bottom. Please inform IT if the problem lasts longer: buffered entries are lost if the terminal loses power and must then be added by request.

### Terminal with two-line display (LCD 1602)

Some terminals have a small two-line display instead of the touch screen. Operation, LED colours and sounds are the same. After holding the card, the display shows two pages one after the other (2.5 seconds each): first type, time and name, then today's working time and the balance.

![Figure 3b: Messages on the LCD terminal](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild3b.png)
