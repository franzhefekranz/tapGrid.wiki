## 14. Mobile clocking with phones

Employees in the field, in the home office or on assembly jobs (abroad too) clock in with their phones. There is no app from an app store: the phone opens the page `https://<server>/mobil/` and puts it on the home screen as a web app. Entries are stored on the phone and transferred as soon as it is back on the company Wi-Fi. **The server stays unreachable from outside**; port 443 is not opened and no VPN is needed.

### 14.1 How it works

- **Pairing:** HR creates a pairing code (8 characters, 24 h, single use). When pairing on the company Wi-Fi, the phone receives its own 256-bit key. The browser stores it as a non-readable key (WebCrypto, `extractable=false`); not even the employee can copy it.
- **Clocking:** every entry gets a sequence number, the phone time in UTC, time zone and UTC offset, the fingerprint of the previous entry (chain) and an HMAC-SHA256 signature.
- **Transfer:** as soon as `/api/mobil/ping` is reachable (i.e. only on the company Wi-Fi) – when the app is opened, when switching back to it, and every minute while it is open. The server recognises entries sent twice by their number.
- **Checks** (`zeit/mobil.py`): signature, unbroken chain, offset between phone clock and server clock since the last connection (changed clock, tolerance 2 min; time zone changes do not count), time before the last transfer, in the future or older than *n* days, order, clock-in/clock-out alternating, work block longer than *n* hours.
- **Acceptance:** inconspicuous entries count immediately and are listed for HR spot checks. Conspicuous ones are recorded as “not validated” with the reason and also appear under **Validation**.
- **Time zones:** both local time (determines the work day and the time shown) and UTC (for duration, breaks and balance) are stored. A shift from 07:30 to 17:15 local time in Shanghai gives 9:45 gross, even though the server is in Germany.

**Limits you should know:** someone who briefly changes the phone clock, clocks in and changes it back before the next connection is not always detected (the offset is the same again); implausible order and gaps are detected, though. This can only be ruled out completely with company phones whose time is locked by MDM. Someone who clears the browser data loses entries not yet transferred (they cannot be forged, but they can be suppressed) – missing times are noticed by the employees themselves. So mobile clocking does not replace trust, but it makes tampering laborious and visible; HR's spot checks are part of it.

### 14.2 Preparing the server

1. **Switch on:** web interface → **Settings** → **Allow mobile clocking with phones**. Adjust the two review limits if needed (default: 30 days, 14 hours).
2. **Update nginx** (only for installations before December 2026): the new `systemd/nginx-tapgrid.conf` serves the root certificate at `http://<server>/ca.crt` so it can get onto the phone.

```bash
cd ~/tapgrid && git pull
sudo cp systemd/nginx-tapgrid.conf /etc/nginx/sites-available/tapgrid
sudo nginx -t && sudo systemctl reload nginx && sudo systemctl restart tapgrid-web
```

3. **Choose the address:** phones do not resolve `.local` names reliably. Use the fixed IP, e.g. `https://192.168.178.50/mobil/`. It must be in the certificate (5.5, second parameter). **Always use the same address** – storage and key belong to the address; with a different address the phone is not paired.
4. **Wi-Fi:** on the company Wi-Fi the phone must be able to reach the server. A guest Wi-Fi with client isolation does not work.

### 14.3 Installing the root certificate on the phone

The phone page needs a secure connection (for the service worker, storage and key). For that the phone has to trust the tapGrid CA. Once per phone, on the company Wi-Fi:

**Android:**

1. In Chrome open `http://192.168.178.50/ca.crt` (with **http**); the file is downloaded.
2. **Settings → Security and privacy → More security settings → Encryption and credentials → Install a certificate → CA certificate** (names vary slightly by manufacturer; search the settings for “certificate”). Confirm the warning and choose `ca.crt` from Downloads.
3. Restart Chrome and open `https://192.168.178.50/mobil/`: no more warning.

**iPhone / iPad:**

1. In **Safari** open `http://192.168.178.50/ca.crt` → **Allow**. “Profile Downloaded” appears.
2. **Settings → Profile Downloaded** (at the top) → **Install**, enter the passcode, confirm **Install**.
3. **Important:** **Settings → General → About → Certificate Trust Settings** → switch on full trust for “tapGrid CA …”. Without this step the warning remains.

The employee then pairs the phone with the code from HR (user manual 3.7) and puts the page on the home screen. This matters on the iPhone: Safari may delete data of websites not used for seven days; web apps on the home screen are exempt.

### 14.4 NFC: clocking with a tag

- **Android (Chrome):** the app shows **Read NFC tag** (hold the company card or any tag to the phone, clock-in/clock-out alternating) and **Write tag**. The latter writes the address `https://<server>/mobil/?stempeln=1` onto a writable NFC sticker (NTAG213/215). Tapping it then opens the app and records an entry right away. Such a sticker can be placed e.g. in the company car or at the home-office desk. Company cards (MIFARE Classic) cannot be written, only read.
- **iPhone:** websites are not allowed to read NFC there. Two ways: (a) use a sticker written as above – when tapped, the iPhone shows a notification, and tapping it opens the page and records an entry; (b) in the **Shortcuts** app → **Automation → New Automation → NFC**, scan the tag, add the action **Open URL** with `https://<server>/mobil/?stempeln=1` and choose **Run Immediately**. The sticker is written once with an Android phone or an NFC app.
- `?stempeln=kommen` or `?stempeln=gehen` instead of `?stempeln=1` always records that type (e.g. two stickers at the front door).

### 14.5 Operation

- **Phone lost or replaced:** HR blocks it under **Mobile clocking** and pairs the new one with a new code.
- **Employee deactivated:** pairing with a new code is no longer possible; block paired phones.
- **Server time:** the phone clock check compares against the server clock. It must be correct (DS3231/time server, 4.5 and 4.6).
- **Log:** pairing codes, pairings, blocking, transfers (number, of which for review) and spot checks are listed under **Log**.
- **Mirroring (5.7):** the mirror service creates the new booking columns (`ts_utc`, `tz`, `utc_offset`, `geraet_id`, `stichprobe`) in the external database by itself. The table `mobile_geraete` is mirrored without key and pairing code.

| Problem | Cause | Solution |
| --- | --- | --- |
| “needs a secure connection (https)” | certificate missing / no full trust (iPhone), or page opened with `http://` | complete 14.3, use the address with `https://` |
| `http://…/ca.crt` does not load | old nginx configuration | 14.2 step 2 |
| Certificate warning despite installed CA | address is not in the certificate | run `zertifikat.sh` again with the IP (5.5) |
| Pairing: “Server not reachable” | phone not on the company Wi-Fi, guest Wi-Fi, server off | check Wi-Fi, open `https://<server>/api/mobil/ping` in the browser |
| Pairing: “Mobile clocking is switched off” | setting off | 14.2 step 1 |
| Many entries “phone clock was changed” | automatic time switched off on the phone, or server clock wrong | switch on automatic time on the phone; check server time (`timedatectl`) |
| “Not paired” after changing the address | storage belongs to the old address | keep using the old address or pair again (transfer open entries with the old address first) |
| NFC buttons missing | iPhone or browser without Web NFC | normal; use Chrome on Android, iPhone see 14.4 |
