## 4. Human resources (HR)

HR has all functions of employees (for their own times) plus the menu items **Attendance**, **Employees**, **Review requests**, **Validation**, **Mobile clocking**, **Cards** and **Holidays**. HR cannot edit administrators and cannot approve its own requests.

### 4.1 Overview

Below the personal tiles is the **Administration** area with counters: how many employees are present right now, how many requests are open, how many entries are waiting for validation and how many unknown cards were read at the terminal. A click leads to the matching page.

![Figure 9: Overview for HR with administration counters](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild09.png)

### 4.2 Attendance

The list shows all active employees with their status (green dot = present), last entry and any absence today. **refresh** loads the current state, e.g. for an evacuation list. A click on a name opens that person's times.

![Figure 10: Attendance list](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild10.png)

### 4.3 Managing employees

**Employees** lists all users with employee number, role, card, weekly target and current balance. Inactive users appear in grey.

![Figure 11: Employee list](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild11.png)

Creating a new employee:

1. Click **+ New employee**.
2. Enter first name, last name, username (login) and an initial password (at least 8 characters). The employee must change it at the first login.
3. Choose the role: HR can assign **Employee**, **Employee with self-recording** or **Human resources**.
4. **Start date / balance start**: the target time counts from this day.
5. Set **Target hours per week**, **Leave days per year** and **Working days**. The daily target is weekly hours ÷ working days (e.g. 20 h on Mon–Wed = 6:40 per day).
6. **Flexitime carry-over**: hours from an old system, e.g. `12.5` or `-3`.
7. Optionally choose a **language** (otherwise the system default applies), assign a card (section 4.4) and **Save**.

![Figure 12: Creating a new employee, below the recently read unknown cards](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild12.png)

To edit, click **edit** in the list. You set a new password by entering it; leave empty = unchanged. Unticking **active** blocks the login and the card; the times are kept.

### 4.4 Assigning cards

New cards are registered without typing in the number:

1. Hold the new card to the terminal once. It shows “Unknown card” in red with the UID.
2. Open **Cards** in the web interface. The card is listed under **Unknown cards** with time and terminal.
3. Choose the employee in the list and click **Assign**. The next entry with this card counts immediately.

![Figure 13: Unknown and assigned cards](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild13.png)

Alternatively, when creating or editing an employee, click one of the recently read cards at the bottom; the UID is copied into the field. **Discard** removes cards read by mistake from the list. Lost card: clear the UID field of the employee and save, then assign a new card.

**USB reader at the desk:** with a 13.56 MHz USB reader that types like a keyboard, click into the UID field and place the card on the reader. A decimal number (e.g. `3569595041`) is converted correctly as well; the card then works at all terminals (setup guide 15.5).

### 4.5 Viewing other employees' times

In **My times**, HR sees a list of all employees at the top right. Each row has **edit** on the right for correcting the day. There is also the button **Export all employees** (one PDF with one page per employee, one Excel file with one sheet per employee, or a combined CSV) and a row for entering absences.

![Figure 14: Monthly view of an employee as seen by HR](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild14.png)

### 4.6 Correcting entries

Use **edit** in the monthly view to open a single day. At the top are net, target and difference, below that all entries.

![Figure 15: Editing a day – the replaced entry stays visible, struck through](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild15.png)

- **Change**: adjust time or type, enter a reason, click **Change**.
- **Delete**: enter a reason, click **Delete** (e.g. for a double entry).
- **New entry**: enter time, type and reason, **Add**.

A reason is always required. Nothing is overwritten: the original entry remains struck through with “(replaced/deleted)”, the new one shows the source “correction”, the reason and your name. Every change is also recorded in the audit log. Use ◀ and ▶ to switch to the previous or next day.

### 4.7 Entering absences

- **Single day**: in the day view, at the bottom under **Absence on this day**, choose the type, tick **half day** if needed, **Save**. “– none –” removes the absence.
- **Period**: in the employee's monthly view, choose dates and type in the row **Absence from / to**, **Enter**. Weekends, days off and public holidays are skipped; the message states the number of working days entered.

| Type | Effect on the balance |
| --- | --- |
| Leave | the daily target is credited, counts against the leave entitlement |
| Sick | the daily target is credited |
| Special leave | the daily target is credited |
| Vocational school / training | the daily target is credited |
| Flexitime (time off in lieu) | no credit, the day is deducted from the balance |

### 4.8 Reviewing requests

**Review requests** lists all open requests with employee, content and reason. The name leads to the month concerned so that you can check the request first.

![Figure 16: Open and recently processed requests](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild16.png)

1. Optionally enter a reply (visible to the employee).
2. **Approve**: an entry is recorded with the source “request”, leave for all working days of the period.
3. **Reject**: nothing is recorded, the employee sees status and reply.

### 4.9 Holidays

Statutory public holidays are calculated automatically for the selected federal state. Add regional holidays here (e.g. Assumption Day in Catholic municipalities of Bavaria), company holidays or half days such as Christmas Eve and New Year's Eve. On a half holiday half the daily target applies. Manual entries can be deleted with **remove**.

![Figure 17: Holidays with manual entries for Christmas Eve and New Year's Eve](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild17.png)

### 4.10 Validating self-recorded times

**Validation** lists all entries of employees with self-recording that nobody has checked yet, one box per employee and day. It shows all entries of the day (open ones dashed), notes, net, target and difference. The number of open entries also appears in the overview under **To validate**.

![Figure 17a: Validating self-recorded times](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild17a.png)

1. If needed, use **Month** to check the context (e.g. whether a clock-out is missing).
2. Tick the entries to be checked (preselected: all open entries of the day).
3. **Validate selected**: the entries become normal entries, your name and the time are saved.
4. **Reject selected**: enter a reason (required), then click. The entries no longer count but remain traceable with the reason.

Four-eyes principle: your own entries and entries of administrators are always validated by another person; the box then shows a note instead of the buttons. For the same reason HR cannot correct its own entries under **edit**. A colleague or the administrator does that.

You assign the role **Employee with self-recording** in the employee form under **Role**.

### 4.11 Mobile clocking: pairing phones and spot checks

Under **Mobile clocking** (only visible if the administrator has switched it on in the settings) you manage the phones of employees who clock in while away.

![Figure 17b: Mobile clocking – pairing code, paired phones and spot check](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild17b.png)

**Pair a phone:**

1. At the bottom, choose the employee, enter a name for the phone (e.g. “Galaxy S24”) and click **Create pairing code**.
2. The green box shows the code and the address. Give both to the employee. The code is valid for 24 hours and can be used once; an employee can have several phones.
3. The employee pairs on the company Wi-Fi (3.7). The list then shows **paired** with a date instead of **waiting for pairing**.

**Import file from phone:** If a phone has no connection to the server, the employee brings the file from the app (3.7), e.g. by mail. Choose the file and click **Import**. The server checks the signature of the phone and of every booking exactly as with a Wi-Fi transfer; the message states how many bookings were newly taken over. Bookings already transferred are skipped, a modified file is rejected. Every import is recorded in the log.

**Server addresses:** Below are all addresses under which phones reach the server. If the server changes network (notebook on a phone hotspot), the new address is added automatically and the certificate is renewed within 30 seconds.

**Block:** **block** a lost, sold or replaced phone right away. It can then no longer transfer anything, not even entries still stored on it. **Unblock** reverses this (e.g. phone found again). Create a new code for a new phone.

**How the server checks:** every entry is signed on the phone and chained to the previous one. On transfer, the server checks the signature, that nothing is missing, whether the phone clock was changed, whether the time is before the last transfer, in the future or too old, whether clock-ins and clock-outs alternate and whether a work block is unusually long (limits in the settings, 5.3).

- **Inconspicuous entries** count immediately and are listed here under **Mobile entries – spot check** with the status **new**.
- **Conspicuous entries** count as well, but are also listed as **not validated** under **Validation** (4.10). The reason is in the note, e.g. “recorded on mobile: phone clock was changed”. Hover over **for review** to see it here too.

**Spot check:** for each entry the list shows the **local time** with place and UTC offset (e.g. “Shanghai (UTC+8)”) and next to it the **time at head office**. Clicking the name opens the day for corrections. Tick the entries you checked and click **Mark selected as reviewed**; **show all** also shows those already reviewed. How many you look at is up to your company – e.g. a few days per employee each week, plus all days with anything conspicuous.

**Time zones:** the work day and time follow the local time at the place of work; duration, breaks and balance are calculated in UTC and are therefore correct across time zone changes. In the day view (4.6), mobile entries show the place, and in the export (CSV, Excel, PDF) the notes or remarks column shows “local time Shanghai (UTC+8)”.

### 4.12 Managing and reporting orders

The menu item **Orders** appears as soon as the administrator has switched on “Assign hours to orders” (5.3).

![Figure 26: Creating, importing and closing orders](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild26.png)

**Create:** enter order number, description and customer and click **Add**. The number must be unique; you can change description and customer in the list at any time and apply them with **Save**.

**Import from the ERP or a spreadsheet:** choose a CSV file and click **Import**. tapGrid recognises semicolon, comma or tab, umlauts in UTF-8 or Windows encoding (Excel “CSV (comma delimited)”) and common column names in the header row:

| Field | recognised column names (examples) |
| --- | --- |
| Order number (required) | Auftragsnummer, Auftragsnr, Nummer, Projekt, Order, Number |
| Description | Bezeichnung, Beschreibung, Titel, Name, Description |
| Customer | Kunde, Kundenname, Customer |
| Status | Status, Aktiv, Offen, Active, Open – “closed”, “done”, “abgeschlossen”, “erledigt” or “0” closes the order |

Without a recognisable header the order is number, description, customer. New numbers are created, existing ones updated; nothing is deleted. The message after the import states how many orders are new, changed or unchanged and which rows had no number. You can repeat the import as often as you like, e.g. every week with the current export from your ERP.

**Close:** remove finished orders from the employees' selection list with **Close**. Hours already assigned are kept; **Reopen** reverses this.

**Orders clocked on the phone:** If an employee chooses an order when clocking in (3.7), the block until clock-out appears automatically as a **⏱ clocked** row on the day page and in the report. If the booking is corrected or rejected, tapGrid recalculates the row. If the order number is unknown on the server (e.g. deleted in the meantime), the booking is taken over without an order and carries a note.

**Distributing hours of other employees:** in an employee's monthly view (4.5) click **Day** – the same page as in 3.8, here also for marking an installation job if employees may not do so themselves.

![Figure 27: Report per order and employee](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild27.png)

**Report:** **Order report** at the top right or a click on an order number. Choose period, order and employee, then **Show**. On the left are the hours per order with the number of people involved, on the right per employee, below every single assignment with its note; a click on the date opens the day. **Excel** provides one sheet with all assignments (hours as decimals for further calculation) and one sheet with the totals per order, **CSV** the same rows for post-calculation or invoicing in the ERP.
