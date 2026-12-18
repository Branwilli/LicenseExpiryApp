# User Acceptance Test (UAT) Cases

**Product:** LicenseTrack · **Build:** `main` @ `b1eff7a` (versionName 1.0) · **Date prepared:** 18 December 2026

## 1. Test environment

| Item | Value |
|---|---|
| Device | Android 8.0+ phone or emulator (also test one Android 13+ device for the notification permission) |
| Backend | Running with a migrated PostgreSQL DB, valid `JWT_SECRET` and SMTP credentials |
| Backend URL in app | `http://10.0.2.2:3000/` (emulator) or HTTPS URL |
| Test mailbox | An inbox the tester can read |
| Tester | A vehicle owner who has not seen the app before |

**Pre-conditions for all cases:** app freshly installed; Notifications and *Alarms & reminders* permissions granted unless the case says otherwise.

**Status key:** Pass / Fail / Blocked. The *Expected today* column records what a review of the current code predicts, so testers know which failures are already-known defects (see SDS §12).

---

## 2. Primary UAT case (full walkthrough)

### UAT-01: Record a licence once and be reminded before it expires

| Field | Detail |
|---|---|
| **Business goal** | The driver no longer has to remember the expiry date (replaces remembering the date from an email or call). |
| **Actor** | Vehicle owner |
| **Requirements** | R1, R3, R4, R6, R8, R10 |
| **Priority** | Critical |
| **Test data** | Name: *Ann Brown* · Email: *ann.test@example.com* · Password: *Passw0rd!2026* · Vehicle: *Toyota*, Car, 2018, plate *1234 AB* · Licence type: *Motor License* · Expiry: today + 8 days · Reminder: 7 days |

**Steps and expected results**

| # | Step | Expected result | Pass/Fail |
|---|---|---|---|
| 1 | Launch the app. | Login screen shows with email, password, backend URL, *Register* and *Continue without an account*. | |
| 2 | Tap *Register*; enter test name, email, password and matching confirmation; submit. | Account is created, token stored, Home screen appears with greeting and empty state "No vehicles added yet". | |
| 3 | Tap the **+** button; enter the vehicle details; confirm. | Vehicle card appears showing brand, plate, type and year; *Vehicles* counter = 1. | |
| 4 | On the card, add a licence: type *Motor License*, expiry = today + 8 days, remind 7 days before; confirm. | Licence row appears under the vehicle with relative countdown "In 7 days" (the countdown rounds down from midnight of the expiry date); badge shows *Expiring Soon* (within 30 days); *Expiring Soon* counter = 1. | |
| 5 | Verify sync: query the DB (`SELECT * FROM license_entries`) or log in on a second device. | The entry exists on the server with `reminder_days_before = 7` and `email_notified = false`. | |
| 6 | Wait for (or set the device clock to) the reminder time, 7 days before expiry (the code fires at 00:00 local time on that day; the design intent is 09:00, see SDS §12). | A heads-up notification "Motor License expiring soon" shows for "Toyota". | |
| 7 | Run the daily reminder job (wait for 08:00 or call `sendDueReminders` manually). | Test mailbox receives "Motor License expiring soon for Toyota" stating the expiry date; `email_notified` becomes `true`. | |
| 8 | Renew (simulated): open the licence, change expiry to + 1 year, Save. | Countdown changes to "In 1 year"; badge returns to *Active*; old alarm cancelled and new one scheduled; `email_notified` resets to `false`. | |

**Overall result:** Pass / Fail  **Tester:** ________  **Date:** ________

**Expected today:** Step 8's server-side reset of `email_notified` also fails (the app's update request never sends that field and the update route is broken). Steps 2 and 7 fail (name not sent at registration; email queries reference missing columns). Step 5 licence creation fails on the server (malformed ownership query). Steps 1, 3, 4 (local part), 6 and 8 (local part) pass.

---

## 3. Supporting UAT cases

### 3.1 Accounts and session

| ID | Scenario | Steps | Expected result | Expected today |
|---|---|---|---|---|
| UAT-02 | Register with invalid data | Submit password of 5 characters; submit mismatched confirmation; submit bad email | Clear inline or server error each time; no account created | Pass (client checks length/match; server validates email) |
| UAT-03 | Duplicate email | Register the same email twice | Second attempt shows "An account with that email already exists" | Blocked by name defect (UAT-01 step 2) |
| UAT-04 | Login success / failure | Log in with correct then incorrect password | Correct: Home. Incorrect: error message, stays on login | Pass (login works; user name not returned) |
| UAT-05 | Offline mode | Tap *Continue without an account*; add a vehicle and licence | Everything works locally; alarm is scheduled | Pass |
| UAT-06 | Idle auto-logout | Log in, background the app for 31 minutes, reopen | Login screen shown; local data still present | Pass |
| UAT-07 | Log out | Settings → Log out | Login screen shown; local vehicles remain | Pass |

### 3.2 Vehicles

| ID | Scenario | Steps | Expected result | Expected today |
|---|---|---|---|---|
| UAT-08 | Add vehicle with blank type/year | Leave type and year empty | Defaults "Car" and "2024" applied | Pass |
| UAT-09 | Delete vehicle | Options → delete on a vehicle with licence and fitness | Vehicle, its entries and alarms disappear; server copy deleted | Local delete passes; server delete fails (query bug); alarms for entries are not cancelled |
| UAT-10 | Vehicles sorted | Add *Toyota* then *Audi* | List shows *Audi* before *Toyota* | Pass |

### 3.3 Licence and fitness entries

| ID | Scenario | Steps | Expected result | Expected today |
|---|---|---|---|---|
| UAT-11 | Add fitness entry | Add fitness expiry for a vehicle | Fitness row with countdown; reminder scheduled | Local passes; server sync fails (route mismatch `/fitnesses` vs `/fitness`) |
| UAT-12 | Date required | Try to save a licence without picking a date | Save does nothing / is blocked | Pass (silent; no message) |
| UAT-13 | Reminder days default | Clear the reminder field, save | Uses 7 days | Pass |
| UAT-14 | Past expiry date | Enter yesterday's date | Shows "Expired 1 day ago" in red; immediate catch-up notification | Pass (notification fires immediately) |
| UAT-15 | Edit entry | Change type, date and lead time | Dashboard updates; alarm replaced | Pass locally |
| UAT-16 | Delete entry | Delete a licence | Row disappears; no further notification | Local passes |

### 3.4 Notifications

| ID | Scenario | Steps | Expected result | Expected today |
|---|---|---|---|---|
| UAT-17 | Reboot persistence | Add licence due in 2 days with 1 day lead; reboot phone | Notification still arrives at the lead time | Pass for licences; **fails for fitness** (BootReceiver ignores fitness) |
| UAT-18 | Permission denied | Deny Notifications permission; wait for the alarm | App explains that reminders will not show | Fail (no explanation; alarm silently skipped) |
| UAT-19 | Fitness vs licence notifications | Two entries on the same day | Two separate notifications | Fail (fitness uses notification id -1) |

### 3.5 Sync and multi-device

| ID | Scenario | Steps | Expected result | Expected today |
|---|---|---|---|---|
| UAT-20 | New device pull | Log in to the same account on a second device | Vehicles, licences and fitness entries appear and alarms are scheduled | Vehicles/licences blocked by server defects; fitness blocked by route mismatch |
| UAT-21 | Offline then online | Add an entry offline, reconnect, wait for sync (≤6 h) | Entry appears on the server | Blocked by server defects |

### 3.6 Non-functional spot checks

| ID | Scenario | Expected result |
|---|---|---|
| UAT-22 | Data isolation | User B cannot see or change user A's vehicles by guessing IDs (expect 404). |
| UAT-23 | Cleartext traffic | Using `http://` to a non-local host is refused; `https://` works. |
| UAT-24 | Usability | A first-time user completes UAT-01 steps 3–4 in under 2 minutes without help. |

---

## 4. Defect log

| Defect ID | Linked case | Description | Severity | Status |
|---|---|---|---|---|
| | | | | |

## 5. Sign-off

| Role | Name | Decision (Accept / Accept with conditions / Reject) | Signature | Date |
|---|---|---|---|---|
| Business owner | | | | |
| Lead tester | | | | |
| Developer | | | | |

**Exit criteria:** all *Critical* cases pass, no open *High* defects, and at least 90% of the remaining cases pass.
