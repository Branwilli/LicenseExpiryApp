# Renewal Process Map: Current vs Proposed

Diagrams use [Mermaid](https://mermaid.js.org/) and render natively on GitHub.

## 1. Current process (as-is): the driver remembers

The expiry date is communicated once (email or call). Nothing reminds the driver afterwards, so the whole process hinges on memory. With several vehicles, the driver must remember every date separately.

```mermaid
flowchart TD
    A([Licence / fitness issued]) --> B[Driver is told the expiry date<br/>by email or phone call]
    B --> C{Driver remembers<br/>each expiry date?}
    C -- "No (forgotten)" --> D[Date passes unnoticed]
    D --> E[Vehicle runs with expired document]
    E --> F[Penalty risk / fine / late fee<br/>caught at roadside or on next visit]
    F --> G
    C -- "Yes, but late" --> G[Rush to gather documents]
    C -- "Yes, in time" --> G
    G --> H[Check fitness certificate and<br/>insurance are valid]
    H --> I{Fitness / insurance<br/>valid?}
    I -- No --> J[Book fitness inspection /<br/>renew insurance first]
    J --> K
    I -- Yes --> K[Renew registration / licence<br/>online or at tax office, and pay]
    K --> L([New certificate issued;<br/>driver must memorise the NEW date])
    L -. "cycle repeats, memory only" .-> B
```

**Pain points**

| # | Pain point | Consequence |
|---|---|---|
| P1 | Date is given once and stored only in the driver's memory | Forgotten renewals |
| P2 | Each vehicle and each document type has its own date | Cognitive load grows with every vehicle |
| P3 | No lead time: awareness often starts at or after expiry | Rushed renewals, penalties |
| P4 | Dependencies (fitness, insurance) are discovered late | Renewal delayed by an earlier step |
| P5 | The new date must be re-memorised after every renewal | The failure repeats every cycle |

## 2. Proposed process (to-be): the app remembers

The driver records each date once. LicenseTrack reminds them on the device and by email, with lead time to fix dependencies, and the driver updates the date straight after renewing.

```mermaid
flowchart TD
    A([Licence / fitness issued]) --> B[Driver receives the expiry date<br/>by email, call or on the certificate]
    B --> C[Driver opens LicenseTrack and records:<br/>vehicle, licence or fitness, expiry date,<br/>reminder lead time]
    C --> D[(Saved on device<br/>+ synced to server)]
    D --> E[App schedules local alarm<br/>server schedules daily email check]
    E --> F{{Reminder lead time reached}}
    F --> G[Phone notification<br/>+ email: 'Motor License for Toyota<br/>expires on 2027-03-31']
    G --> H[Driver checks dashboard:<br/>which items are amber/red]
    H --> I{Fitness and insurance<br/>valid?}
    I -- No --> J[Use the lead time to get fitness<br/>inspection / renew insurance]
    J --> K
    I -- Yes --> K[Renew registration / licence<br/>online or at tax office, and pay]
    K --> L[Driver edits the entry with the<br/>NEW expiry date]
    L --> M[Old reminders cancelled,<br/>new reminders armed automatically]
    M --> E
    F -. "ignored or snoozed" .-> N[Dashboard keeps item amber/red<br/>until the date is updated]
    N --> H
```

**Improvements**

| Pain point | How the proposed process addresses it |
|---|---|
| P1 | The date lives in the app and on the server, not in memory |
| P2 | One dashboard lists every vehicle with a colour-coded countdown |
| P3 | Reminder fires N days before expiry (default 7, user-set) on phone and email |
| P4 | Lead time leaves room to fix fitness or insurance before renewing |
| P5 | Editing the entry re-arms reminders, so no re-memorising |

## 3. Swimlane view (proposed)

```mermaid
sequenceDiagram
    actor D as Driver
    participant A as LicenseTrack app
    participant S as Backend + cron
    participant M as Email (SMTP)
    participant T as Licensing authority

    D->>A: Add vehicle, licence expiry, reminder days
    A->>A: Save in Room, schedule exact alarm
    A->>S: Sync entry (when online and logged in)
    Note over A,S: Time passes...
    S->>M: 08:00 daily: send due-soon email
    M-->>D: Email reminder
    A-->>D: Local notification at lead time
    D->>T: Renew (verify fitness and insurance, pay)
    T-->>D: New certificate and expiry date
    D->>A: Edit entry with new expiry date
    A->>A: Cancel old alarm, schedule new one
    A->>S: Sync updated entry, reset email_notified
```

## 4. Gaps between the proposed process and the current code

| Proposed step | Code today | Needed |
|---|---|---|
| Phone notification at lead time | Implemented (`AlarmScheduler`) | Notification tap should open the app; fix fitness notification id |
| Email at lead time | Cron uses a fixed 30-day window and skips fitness | Use each entry's `reminder_days_before`; include fitness; fix broken queries |
| "Renewed" shortcut | Not present; user must use Edit | Add a *Mark renewed* action (requirement R12) |
| Multiple reminders (30/7/1) | One reminder per entry | Requirement R13 |
| Link to renewal site | Not present | Requirement R14 |
