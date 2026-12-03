## 1. Overview

tapGrid consists of two parts: the **terminal** at the entrance, where you clock in and out with your card, and the **web interface**, where you view and export your times and submit requests. Both use the same data; an entry made at the terminal is visible on the web immediately.

### Roles

Every user has exactly one role. Higher roles can do everything the roles below them can do.

| Role | Who | Additional permissions |
| --- | --- | --- |
| Employee | all staff | view and export own times, totals, balance and leave; submit correction and leave requests |
| Employee with self-recording | field service, working from home, installation | enter own clock-in/clock-out times directly, without a request; the entries count immediately and are marked as “not validated” until HR has validated them |
| Human resources (HR) | HR, team leads | manage all employees (except administrators), assign cards, correct entries, validate self-recorded times, maintain absences and holidays, decide on requests, see attendance, export for everyone |
| Administrator | IT / management | assign the HR and admin roles, edit administrators, deactivate employees, manage terminals, settings, audit log, backup |

### Logging in

1. Open the address of the terminal in the browser, e.g. `https://tapgrid.local` or `https://<IP address>` (ask your administration).
2. Enter username and password, click **Log in**.
3. On the first login the system asks you to set your own password (at least 8 characters).

The connection is encrypted (HTTPS). If the browser reports “Your connection is not private” on the first visit, IT has not yet installed the tapGrid root certificate on this PC. In that case do not simply confirm the warning, inform IT instead.

After 30 minutes without activity you are logged out automatically. After three wrong passwords, logging in is blocked for a short time; the waiting time grows with every further failed attempt (at most 5 minutes).

![Figure 1: Login page](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild01.png)

### Language

At the very bottom of every page you see the available languages, e.g. “Deutsch · English”. One click switches the web interface; logged-in users keep their choice permanently. Without a choice of your own, tapGrid follows the language setting of the browser and otherwise the default language set by the administrator. Exports (PDF, Excel, CSV) appear in the selected language; the date format and decimal separator adapt as well. The language of the terminals is set by the administrator (section 5.3).
