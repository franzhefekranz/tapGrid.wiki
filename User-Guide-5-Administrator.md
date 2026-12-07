## 5. Administrator

The administrator may do everything HR may do and additionally has the menu items **Settings**, **Terminals** and **Audit log**. Create at least two administrators so that access does not depend on one person.

### 5.1 Assigning roles and managing administrators

In the employee form all roles are available to the administrator, including **Administrator**. The administrator can also edit other administrators and reset their password. Your own role cannot be changed, so that nobody locks themselves out by mistake.

![Figure 18: Editing an employee as administrator, the role list also contains “Administrator”](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild18.png)

### 5.2 Deactivating employees

In the employee list, administrators see **deactivate** behind every active employee. After a confirmation the login is blocked and the card is released so that it can be reassigned. The time records are not deleted, because working time records must be kept (at least 2 years).

![Figure 19: Employee list with “deactivate”](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild19.png)

### 5.3 Settings

![Figure 20: Settings and backup](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild20.png)

| Setting | Effect |
| --- | --- |
| Company name | appears in the header of the web interface, in the PDF record and on the terminal |
| Federal state | determines the automatically calculated public holidays |
| Default language | language of the terminals, the exports and the web interface for users without a choice of their own |
| Greeting on the terminal | text in the blue hint of the idle screen; leave empty and every terminal shows “Please hold your card here” in its language |
| Show hours as | decimal number (default, 7.75 h = 7 hours 45 minutes) or hours:minutes (7:45 h); applies to web interface, exports, terminals and phones. Clock times are always shown as 07:42 |
| “Clock in” without “clock out” counts as forgotten after … hours | default 16; increase accordingly for night shifts longer than 16 h |
| Deduct statutory breaks automatically | on: deduction according to § 4 ArbZG; off: only clocked breaks count |
| Employees may mark their own days as installation jobs | on (default): everyone marks their own days (3.8); off: HR only |
| Assign hours to orders | enables the menu item **Orders** (4.12) and hour distribution on the day page (3.8) |
| Allow mobile clocking with phones | enables the menu item **Mobile clocking** and the phone page `/mobil/` (4.11); off: phones can neither pair nor transfer |
| Single user | for the self-employed with a single user (setup guide 0.6): hides requests, attendance, cards and terminals and allows validating your own bookings. Leave it off in companies – the four-eyes principle applies there |
| Mobile entries older than … days go to review | default 30; older entries are accepted but marked as not validated |
| Work blocks longer than … hours go to review | default 14; longer blocks between clock-in and clock-out go to review |

The terminals pick up company name, greeting and language within a minute. A single terminal can have its own language (entry `sprache` in its `config.ini`, see the setup guide). The setup guide describes in the chapter “Languages” how further languages are added.

### 5.4 Backup

Under **Settings → Download backup** you receive a complete copy of the database as a `.db` file, even while people are clocking at the terminal. Recommendation: back up once a week and keep the copy outside the Pi. To restore, IT replaces the database file on the Pi while the service is stopped.

### 5.5 Audit log

**Audit log** shows the last 500 actions with time, user and details: logins, exports, created and changed employees (with a list of the changed fields), entry corrections with old and new value and reason, absences, card assignments, request decisions, settings and backups.

![Figure 21: Audit log](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild21.png)

### 5.6 Managing terminals

Besides the terminal on the server, any number of additional terminals can record entries. Each one logs on to the server with its own access key (token). Under **Terminals** you see all terminals with their status: **online** means the terminal has reported within the last 3 minutes. The time of the last report, IP address and software version are shown as well.

![Figure 21a: Terminals, directly after creating a new terminal](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild21a.png)

Creating a new terminal:

1. Enter a name at the bottom (e.g. “Workshop”), click **Create**.
2. The yellow box shows the ready-made lines for the terminal's `config.ini` with server address and token. **Copy them now**: the token is shown only this once.
3. IT enters the lines on the terminal (see setup guide). After starting, it appears here as online.

- **Block**: the terminal can no longer record entries, immediately, e.g. after theft or when taken out of service. **Unblock** reverses this.
- **New token**: creates a new key, the old one becomes invalid immediately. The `config.ini` on the terminal must then be updated.

In the **Settings**, the **lock time for the same card** applies to all terminals (default 60 seconds).
