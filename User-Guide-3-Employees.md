## 3. Employees

As an employee you see three menu items at the top: **Overview**, **My times** and **Requests**. On the right are your name, your role, **Password** and **Log out**.

### 3.1 Overview

The start page shows at a glance where you stand.

![Figure 4: Overview of an employee](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild04.png)

| Tile | Content |
| --- | --- |
| Status | Present (green dot) or Absent, with the last entry |
| Today (net) | today's working time after break deduction; “running” while you are clocked in |
| This week | working time plus credits (leave, sick) of the current week, below it the weekly target |
| This month | actual time of the month, target to date and the difference |
| Flexitime balance | your time account since your start date including carry-over; red = minus hours |
| Leave | remaining days in the year; entitlement, taken and already planned |

If entries are missing in the current month, a yellow notice with a link to the requests appears.

### 3.2 My times

This page shows one month day by day. Use ◀ and ▶ to page through the months, or jump directly via the month field.

![Figure 5: Monthly view “My times”](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild05.png)

| Column | Meaning |
| --- | --- |
| Entries | ▶ = clock in (green), ■ = clock out (orange), purple = corrected by HR or added by request; hovering shows the reason |
| Gross | time between clock in and clock out |
| Break | clocked breaks (gaps between clock out and clock in) |
| Deduction | break deducted automatically according to the Working Hours Act |
| Net | gross minus deduction = working time counted |
| Target | daily target (weekly hours ÷ working days); 0 on holidays and days off |
| Diff. | net + credit − target; green = plus, red = minus |
| Remark | Holiday, absence (vacation, sick …), 🔧 installation, warnings such as ⚠ “Clock-out missing after 07:52” and – if orders are switched on – “Orders 8.00 of 8.50” (red as long as time is still unassigned) |
| Day | opens the day page: mark an installation job and distribute hours to orders (3.8) |

Weekends are grey, holidays light blue, and today has a blue bar on the left. The tiles above the table summarise the month; “Balance at month end” is your time account on the last day of the month.

### 3.3 Exporting times

The export is located directly above the monthly table.

![Figure 6: Export bar](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild06.png)

1. Choose **From** and **To** (preset to the month shown, at most 400 days).
2. Choose the **format**:
   - **PDF (record)**: monthly record in landscape format with totals, balance and signature fields; for filing or signing.
   - **Excel**: hours as decimal numbers (8.50 = 8 h 30 min), for further calculations.
   - **CSV**: hours in the configured format (default decimal, e.g. 7.75) plus a net decimal column, semicolon-separated; opens in Excel with umlauts.
3. Click **Export**; the file is downloaded.

**Print** prints the page as shown, without menu and forms.

### 3.4 Submitting requests

On the **Requests** page you request missing entries and absences. HR decides on them; nothing is recorded until the request is approved.

![Figure 7: Submitting requests and following their status](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild07.png)

**Add an entry** (left), e.g. if you forgot to clock out:

1. Enter date and time, choose the type **Clock in** or **Clock out**.
2. Enter a reason (required), click **Submit request**.

**Leave / absence** (right):

1. Choose the from and to dates; weekends and public holidays are skipped automatically.
2. Choose the type: leave, special leave, vocational school/training or flexitime (time off in lieu, deducted from the balance).
3. Optionally add a remark, then **Submit request**.

Sick notes are entered by HR. At the bottom under **My requests** you see the status (open, approved, rejected) with the person who processed it and the reply. You can delete open requests with **Withdraw**.

### 3.5 Changing password and language

Click **Password** at the top right, enter the current password and the new password twice (at least 8 characters), **Save**. Forgot your password: HR or the administrator sets a new initial password; you choose your own again at the next login.

Below that you set your **language**. “Same as browser / system default” removes your own choice again.

![Figure 8: Changing password and language](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild08.png)

### 3.6 Recording times yourself (role “self-recording”)

Employees with the role **Employee with self-recording** also have the menu item **Record time**. There they enter their times themselves, without a request, e.g. in field service, on installation jobs or when working from home. They can still clock in and out at the terminal as usual.

![Figure 8a: Recording time](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild8a.png)

- **Clock now** (today only): optionally enter a note and click **Clock in** or **Clock out**. The time is taken from the server.
- **Add**: choose the day with ◀ ▶ or the date field, enter time, type and note, **Add**. Days in the future are blocked.
- **Change or delete**: only possible for your own entries that have not yet been validated.

All self-recorded entries count immediately in the daily and monthly totals and the balance. Until HR has checked them, they are marked with a dashed outline as **not validated**, in the export with “?” after the time or “not validated” in the notes. If HR rejects an entry, it disappears from the calculation; the reason is shown in HR's day view and in the audit log. At the bottom of the page, **All entries not yet validated** lists everything that is still open.

### 3.7 Clocking with your phone (field work, home office, assembly)

If HR has set it up for you, you can clock in and out with your phone while away. The phone needs **no internet** for this: every entry is stored on the phone and transferred as soon as it is back on the **company Wi-Fi**. There is no connection to the server from outside.

**Set up once (on the company Wi-Fi):**

1. IT installs the company certificate on the phone (see setup guide, chapter 14). Without the certificate the page reports that it “needs a secure connection”.
2. HR gives you a **pairing code** (8 characters, valid for 24 hours) and the address, e.g. `https://192.168.178.50/mobil/`.
3. Open the address – Android: in **Chrome**, iPhone: in **Safari** – enter the code and tap **Pair**. “Paired for …” with your name appears at the top.
4. Add the page to the home screen (Chrome: ⋮ → **Add to Home screen**; Safari: Share □↑ → **Add to Home Screen**). It then opens like an app, even without a network.

<img src="https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild22.png" alt="Figure 8b: Pairing the phone" width="40%">

<img src="https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild23.png" alt="Figure 8c: Clocked and transferred" width="30%">

**Clocking:** open the app and tap **Clock in** or **Clock out**. “Next entry” shows what comes next. There are three ways:

- **Button** in the app, as above.
- **NFC tag (Android):** tap **Read NFC tag**, then hold the tag (e.g. your company card) to the phone. Clock-in and clock-out alternate.
- **Tag that opens the app (Android and iPhone):** **Write tag** (Android) writes an NFC sticker so that tapping it opens the app and records an entry right away. On the iPhone, IT sets up a shortcut for this (chapter 14).

**Choose an order** (if your company has orders switched on): Before **Clock in**, pick an order from the list. The time until the next **Clock out** is credited to this order; below the button you see which order is running. If you move to another order at the same customer, choose the new order and tap **Switch order** – this books clock-out and immediately clock-in again. You can clock in and out as often as you like per day. The choice is optional: time without an order is assigned later on the day page (3.8). The list is refreshed from the server with every transfer and is therefore also available offline.

Every entry is stored with the **local time**. On an assembly job in Shanghai, the time sheet therefore shows 07:30 local time, not 00:30 German time; the duration is still calculated correctly, even if you change time zones while travelling. In **My times** such entries are marked with 🌐.

**Without network:** The booking appears under **not yet transferred**. Back on the company Wi-Fi, open the app once (or tap **Transfer now**); afterwards the number is back at 0 and **today** and **balance** are up to date. While the app is open it retries every minute by itself. If the usual address does not answer, the app tries all addresses the server last reported plus those entered by hand (**Another server address**, e.g. the IP address of a notebook on the phone hotspot – it is shown in tapGrid under **Mobile clocking**).

**Transfer as file:** If there is no shared network with the server, tap **Transfer as file**. The app creates a signed file with all bookings not yet transferred and offers it for sharing (mail, messenger, cloud) or saves it as a download. HR or you yourself import it under **Mobile clocking → Import file from phone** (4.11). The bookings stay on the phone until they are confirmed via Wi-Fi or you tap **Delete exported** after the import; the server recognises bookings imported twice or additionally transferred via Wi-Fi and takes them over only once.

<img src="https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild24.png" alt="Figure 8d: Recorded without a network – the entry waits on the phone" width="30%">

**Please note:**

- **Do not clear the page's browser data** and do not uninstall the app while anything is “not yet transferred” – otherwise those entries are lost and must be added via a request.
- **Do not set the phone's clock manually.** Keep automatic time and time zone switched on; the server detects changed clocks, and the entries then go to HR for review.
- **iPhone:** open the app at least once a week, or use it from the home screen, otherwise Safari may delete its data.
- **Phone lost or replaced:** tell HR right away. HR blocks the old phone and gives you a new pairing code. Entries that were still on the old phone have to be added via a request.
- Times recorded on mobile count immediately. HR spot-checks them; anything conspicuous (e.g. a changed clock) is listed as **not validated** for review.

### 3.8 Installation jobs and distributing hours to orders

In the monthly view (3.2) the **Day** link at the end of each row leads to the day page. There you add two things the terminal cannot know:

![Figure 25: Day page with installation job and hours per order](https://raw.githubusercontent.com/franzhefekranz/tapGrid/main/docs/anleitung/bilder/en/bild25.png)

**Installation job:** tick the box and click **Save** if you were on an installation job or in the field that day. Then no break is deducted automatically; the time between clock-in and clock-out minus clocked breaks counts. The break requirement of the Working Hours Act also applies on installation jobs – take your breaks and clock them, or follow your company's arrangement. Whether you may tick the box yourself is set by the administrator (5.3); otherwise HR marks the day. Every change is logged, and HR can remove the marking at any time.

**Hours per order** (only if your company has switched it on): choose the order from the list, enter the duration and click **Add**. The duration can be entered as `2:30` or `2.5` (hours). You can split a day across any number of orders; the tile at the top shows how much is still open. If nothing is assigned yet, the full net time is already in the field. Delete a wrong row with **Delete** and enter it again.

- The assignment changes neither your bookings nor your balance; it only shows what the time was used for.
- Hours can be entered for today and past days, not in advance.
- Only open orders appear in the list. If an order is missing, contact HR.
- Rows marked **⏱ clocked** come from blocks you clocked on the phone with an order (3.7). They are calculated from the bookings and change with them; to change one, correct the booking, not the row.
- If you assign more than you worked, you see a red notice; it is saved anyway so nothing is lost. Please check whether a booking is missing.
