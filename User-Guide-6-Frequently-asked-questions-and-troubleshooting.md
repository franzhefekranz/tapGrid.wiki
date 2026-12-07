## 6. Frequently asked questions and troubleshooting

### Terminal and cards

| Problem | Cause | Solution |
| --- | --- | --- |
| Terminal shows red “Unknown card” | card is not assigned to anyone | HR assigns the card under **Cards** (4.4) |
| Terminal shows red “Card blocked” | employee is inactive | HR or admin sets the employee to active again |
| Terminal shows yellow “Already booked” | Card presented again within 60 s | do nothing; a booking is possible again after 60 s |
| Card does not beep | card too far away, at an angle, or not a 13.56 MHz chip (MIFARE) | place the card flat and centred on the symbol; check the status line on the terminal |
| Status line “RFID reader error” | reader not reachable | IT: check wiring and SPI (see README) |
| Terminal shows orange “SAVED” | Server briefly unreachable | do nothing, the booking will be submitted later; inform IT if the fault persists |
| Terminal reports “Terminal not authorised on the server” | terminal blocked or wrong token | admin checks under **Terminals** |

### Times and web interface

| Problem | Cause | Solution |
| --- | --- | --- |
| Wrong entry (clock out instead of clock in) | toggle logic after a forgotten entry | submit a correction request; HR corrects the day |
| Day shows ⚠ “Clock-out missing” | did not clock out in the evening | request “add an entry” with type **Clock out** |
| Minus on a day despite full attendance | break deduction according to the Working Hours Act | check the **Deduction** column; clocked breaks are counted |
| Leave missing in the balance | request still open | check the status under **Requests** |
| Menu item **Record time** missing | role is not “Employee with self-recording” | ask HR |
| Own entry cannot be changed | already validated or not a self-recorded entry | submit a correction request |
| “You are not allowed to open this page” | function belongs to a higher role | ask HR or the administrator |
| “Invalid form token” | page was open too long, session expired | reload the page, log in again if necessary |
| Login blocked | several wrong passwords | wait briefly; ask HR if you forgot your password |
| Phone: “needs a secure connection” | company certificate missing on the phone, or the page was opened with `http://` | IT installs the certificate; open the address with `https://` |
| Phone: “No company Wi-Fi – entries stay stored” | not on the company Wi-Fi, or server off | open the app on the company Wi-Fi; the entries are not lost |
| Phone: “This phone is blocked” / “no longer paired” | HR blocked the phone or removed the pairing | contact HR; add open entries via a request |
| Phone: “Pairing code invalid or expired” | typo, older than 24 h or already used | get a new code from HR |
| Mobile entry shows as “not validated” | the server detected something conspicuous (reason in the note) | HR checks under **Validation** |
| Browser reports “Your connection is not private” | root certificate missing on the PC | IT installs the certificate; do not simply confirm |
| Web interface in the wrong language | browser language or saved choice | choose the language at the bottom of the page or set it under **Password** |

*The screenshots come from a test installation with fictitious employees. The images of the touch terminal and the LCD display are recreated in the design of the terminal program; on the real display fonts and spacing may differ slightly.*
