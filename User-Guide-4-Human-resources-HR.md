## 4. Human resources (HR)

HR has all the functions of employees (for their own times) plus the menu items **Attendance**, **Employees**, **Review requests**, **Cards** and **Holidays**. HR cannot edit administrators and cannot approve its own requests.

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
