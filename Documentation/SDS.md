# Software Design Specification (SDS)

**Product:** LicenseTrack (repository: LicenseExpiryApp)
**Version:** 1.0 (reverse-engineered from code at commit `b1eff7a`)
**Date:** 18 December 2026

---

## 1. Introduction

### 1.1 Purpose
This document describes how LicenseTrack is designed and built, so that developers can maintain, fix and extend it. It maps to the requirements in `docs/04-SRS.md`.

### 1.2 Design goals
1. **Offline-first**: reminders never depend on the network.
2. **Simple and cheap to run**: one small Express service and one Postgres database.
3. **Idempotent reminders**: a per-entry `email_notified` flag prevents duplicate emails.
4. **User isolation**: every server resource is reached through the authenticated user.

---

## 2. System architecture

### 2.1 Context and containers

```mermaid
flowchart TB
    subgraph Phone["Android device"]
        UI["Compose UI<br/>MainActivity"]
        VM["LicenseViewModel"]
        REPO["LicenseRepository"]
        SYNC["SyncRepository"]
        ROOM[("Room DB<br/>vehicle_expiry")]
        ALARM["AlarmScheduler<br/>AlarmReceiver / BootReceiver"]
        WORK["SyncWorker<br/>every 6 h"]
        CFG["AppConfig<br/>SharedPreferences"]
        NET["Retrofit + AuthInterceptor"]
        UI --> VM --> REPO --> ROOM
        VM --> SYNC --> NET
        VM --> ALARM
        WORK --> SYNC
        WORK --> ALARM
        SYNC --> REPO
        NET --> CFG
    end
    subgraph Server["Node.js backend"]
        MW["requireAuth (JWT)"]
        RT["Routers: auth, users, vehicles,<br/>licenses, fitness, notify"]
        CRON["node-cron 08:00"]
        MAIL["Nodemailer"]
        POOL["pg Pool"]
        MW --> RT --> POOL
        CRON --> RT
        RT --> MAIL
    end
    PG[("PostgreSQL")]
    SMTP["SMTP relay"]
    NET -- "HTTPS JSON" --> MW
    POOL --> PG
    MAIL --> SMTP
```

### 2.2 Architectural style
- **Android**: MVVM with a repository layer. State is exposed as `StateFlow` built from Room `Flow` queries; the UI is a set of stateless composables driven by the ViewModel.
- **Backend**: layered Express application (middleware → route handlers → SQL via `pg`); no ORM.
- **Sync model**: local-first with a *push then pull* strategy using `remoteId` to link local and server rows. Server is not authoritative for local edits made while offline (last write from the device that syncs).

---

## 3. Android application design

### 3.1 Package structure

| Package | Responsibility |
|---|---|
| `com.example.licenseexpiry` | `LicenseExpiryApp` (Application): session check, lifecycle observer, initial sync, periodic WorkManager scheduling |
| `.data` | Room entities (`Vehicle`, `LicenseEntry`, `FitnessEntry`), `LicenseDao`, `AppDatabase`, `LicenseRepository`, `SyncRepository`, `AppConfig` |
| `.network` | `ApiService` (Retrofit interface + DTOs), `AuthInterceptor`, `RetrofitProvider` |
| `.notifications` | `AlarmScheduler`, `AlarmReceiver`, `BootReceiver`, `NotificationHelper`, `SyncWorker` |
| `.ui` | `MainActivity` (screens and dialogs), `LicenseViewModel` |

### 3.2 Local data model (Room, DB version 3)

```mermaid
erDiagram
    VEHICLE ||--o{ LICENSE_ENTRY : has
    VEHICLE ||--o{ FITNESS_ENTRY : has
    VEHICLE {
        long id PK
        string brand
        string vehicleType "default Car"
        string vehicleYear "default 2024"
        string plateNumber
        string ownerNotes
        long remoteId "null until synced"
    }
    LICENSE_ENTRY {
        long id PK
        long vehicleId FK
        string licenseType "e.g. Motor License"
        long expiryDateMillis "midnight epoch ms"
        int reminderDaysBefore "default 7"
        bool emailNotified
        bool alarmScheduled
        long remoteId
    }
    FITNESS_ENTRY {
        long id PK
        long vehicleId FK
        long expiryDateMillis
        int reminderDaysBefore
        bool emailNotified
        bool alarmScheduled
        long remoteId
    }
```

Foreign keys cascade on delete. The database uses `fallbackToDestructiveMigration()`: a schema bump wipes local data (acceptable only pre-release).

### 3.3 Key classes

**`AppConfig`**: SharedPreferences wrapper holding backend URL (default `http://127.0.0.1:3000/`), JWT, user email/id, and session markers `wasRunningCleanly` and `lastActiveTime`. `isLoggedIn` is `authToken != null`; `logOut()` clears auth data only.

**`LicenseViewModel`**: single ViewModel for all screens. Exposes `vehicles`, `allLicenses`, `allFitness`, `isLoggedIn`. Coordinates *write to Room → schedule alarm → push to server* for each add/update/delete. Rebuilds `SyncRepository` when the backend URL changes.

**`SyncRepository`**: `register`, `login`, per-record push (`syncVehicle`, `syncLicense`, `syncFitness`), updates and deletes, `syncAllPending`, and `pullFromBackend` (merge by `remoteId`; returns newly inserted licences so the caller can schedule alarms).

**`AlarmScheduler`**: `setExactAndAllowWhileIdle(RTC_WAKEUP, expiry − N days)`. Licence PendingIntent request code = entry id; fitness = entry id + 100000. Skips silently if exact-alarm permission is missing (Android 12+).

**`AlarmReceiver`**: builds a notification "`<type>` expiring soon / `<vehicle>'s <type> is about to expire.`" on a high-importance channel.

**`BootReceiver`**: on `BOOT_COMPLETED`, uses `goAsync()` and a coroutine to reschedule every licence alarm.

**`SyncWorker`**: periodic (6 h, network connected). Order: backfill alarms for entries with `alarmScheduled = false` → push unsynced → pull from backend → schedule alarms for newly pulled licences.

### 3.4 Navigation
`AppRoot` holds a `Screen` sealed class state: `Login`, `Register`, `Home`, `Settings`. Start screen is `Home` if a token exists, otherwise `Login`. "Continue without an account" goes straight to `Home`.

### 3.5 Session handling
`LicenseExpiryApp.onCreate` and a `ProcessLifecycleOwner` observer log the user out (clear token) when the app was not cleanly stopped or has been idle for more than 30 minutes; `onStop` records the stop time.

### 3.6 Status calculation (UI)
`formatRelativeDays`: `days = floor((expiry − now) / 1 day)`; `< 0` expired, `0` today, `< 30` days, `< 365` months (days/30), else years. `relativeDaysColor`: red `< 0`, amber `≤ 30`, green otherwise. "Expiring soon" counts any entry with `expiry − now ≤ 30 days` (including expired ones).

---

## 4. Backend design

### 4.1 Module structure

| File | Responsibility |
|---|---|
| `index.js` | Loads env, mounts `/health`, auth router, `requireAuth`, then protected routers; starts the cron job |
| `middleware/auth.js` | `requireAuth` verifies the Bearer JWT and sets `req.userId`; `signToken(userId)` issues 30-day tokens |
| `routes/auth.js` | `POST /auth/register`, `POST /auth/login` (bcrypt, 12 rounds) |
| `routes/users.js` | `GET /me` |
| `routes/vehicles.js` | List/create/delete vehicles for `req.userId` |
| `routes/licenses.js` | Licence CRUD with ownership helpers |
| `routes/fitness.js` | Fitness CRUD with ownership helpers |
| `routes/notify.js` | Per-entry notify endpoints, `sendDueReminders(withinDays)` |
| `cron/dailyReminders.js` | `0 8 * * *` schedule calling `sendDueReminders(30)` |
| `db/pool.js`, `migrate.js`, `schema.sql` | Connection pool (optional SSL), idempotent migration |

### 4.2 Database schema (PostgreSQL)

```mermaid
erDiagram
    USERS ||--o{ VEHICLES : owns
    VEHICLES ||--o{ LICENSE_ENTRIES : has
    VEHICLES ||--o{ FITNESS_ENTRIES : has
    USERS {
        serial id PK
        text name
        text email UK
        text password_hash
        timestamptz created_at
    }
    VEHICLES {
        serial id PK
        int user_id FK
        text brand
        text vehicle_type "NOT NULL"
        text vehicle_year "NOT NULL"
        text plate_number
        text owner_notes
        timestamptz created_at
    }
    LICENSE_ENTRIES {
        serial id PK
        int vehicle_id FK
        text license_type
        date expiry_date
        int reminder_days_before "default 7"
        bool email_notified "default false"
        timestamptz created_at
    }
    FITNESS_ENTRIES {
        serial id PK
        int vehicle_id FK
        date expiry_date
        int reminder_days_before "default 7"
        bool email_notified "default false"
        timestamptz created_at
    }
```

Indexes: `vehicles(user_id)`, `license_entries(vehicle_id)`, `license_entries(expiry_date)`, `fitness_entries(vehicle_id)`, `fitness_entries(expiry_date)`. All FKs `ON DELETE CASCADE`.

### 4.3 Authorisation design
Every protected handler must resolve the resource through `req.userId` (from the JWT): vehicles by `user_id`; entries by joining to `vehicles.user_id`. A non-owned resource returns 404 (not 403) so IDs are not revealed.

### 4.4 Email design
One shared Nodemailer transport (host/port/secure/user/pass from env). Message: subject `"<type> expiring soon for <vehicle>"`, plain-text and HTML body with the expiry date as `YYYY-MM-DD`. The reminder job selects unnotified entries due within the window, sends one email each inside a try/catch, then sets `email_notified = true`.

---

## 5. Key runtime behaviour

### 5.1 Add licence (offline-first)

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Compose UI
    participant VM as LicenseViewModel
    participant R as Room
    participant AS as AlarmScheduler
    participant SR as SyncRepository
    participant API as Express API
    participant DB as PostgreSQL
    U->>UI: Save licence (type, date, days)
    UI->>VM: addLicense(...)
    VM->>R: insertLicense
    VM->>AS: scheduleReminder(expiry - N days)
    VM->>R: set alarmScheduled = true
    VM->>SR: syncLicense(entry)
    alt logged in and online
        SR->>API: POST /vehicles/{remoteVehicleId}/licenses
        API->>DB: INSERT license_entries
        API-->>SR: 201 {id,...}
        SR->>R: save remoteId
    else offline or logged out
        SR-->>VM: no-op (SyncWorker retries within 6 h)
    end
```

### 5.2 Daily email reminder

```mermaid
sequenceDiagram
    participant C as node-cron (08:00)
    participant N as sendDueReminders
    participant DB as PostgreSQL
    participant M as SMTP
    C->>N: run(30)
    N->>DB: SELECT unnotified entries with expiry <= today + window
    loop each entry
        N->>DB: join vehicle + user (email)
        N->>M: sendMail(to owner)
        N->>DB: UPDATE email_notified = true
    end
    N-->>C: count sent
```

### 5.3 Login and initial pull
`login` → store token/email/id → `syncAllPending()` (push offline data) → `pullFromBackend()` (merge server data, return new licences) → schedule alarms for those licences.

### 5.4 Reboot recovery
`BOOT_COMPLETED` → `BootReceiver` → for each licence in Room, `scheduleReminder`. Entries whose time already passed fire almost immediately.

---

## 6. Interface design (REST API)

Base: `http(s)://<host>:3000`. JSON bodies. Errors: `{ "error": "<message>" }`.

| Method & path | Auth | Request | Success | Errors |
|---|---|---|---|---|
| `GET /health` | No | none | 200 `{status:"ok"}` | |
| `POST /auth/register` | No | `{name,email,password}` | 201 `{token,user}` | 400 validation; 409 duplicate; 500 |
| `POST /auth/login` | No | `{email,password}` | 200 `{token,user}` | 400; 401; 500 |
| `GET /me` | Yes | none | 200 `{id,email,created_at}` | 401; 404 |
| `GET /vehicles` | Yes | none | 200 `[Vehicle]` (brand asc) | 401 |
| `POST /vehicles` | Yes | `{brand,plateNumber,vehicleType,vehicleYear,ownerNotes?}` | 201 `Vehicle` | 400 |
| `DELETE /vehicles/:id` | Yes | none | 204 | 404 |
| `GET /vehicles/:vehicleId/licenses` | Yes | none | 200 `[License]` (expiry asc) | 404 |
| `POST /vehicles/:vehicleId/licenses` | Yes | `{licenseType,expiryDate:"YYYY-MM-DD",reminderDaysBefore?}` | 201 `License` | 400; 404 |
| `PUT /licenses/:id` | Yes | any of `licenseType, expiryDate, reminderDaysBefore, emailNotified` | 200 `License` | 404 |
| `DELETE /licenses/:id` | Yes | none | 204 | 404 |
| `GET/POST /vehicles/:vehicleId/fitness` | Yes | POST: `{expiryDate,reminderDaysBefore?}` | 200 / 201 | 400; 404 |
| `PUT /fitness/:id` | Yes | `{expiryDate,reminderDaysBefore?}` | 200 | 400; 404 |
| `DELETE /fitness/:id` | Yes | none | 204 | 404 |
| `POST /licenses/:id/notify` | Yes | none | 200 `{status:"sent"}` | 404; 502 |
| `POST /fitness/:id/notify` | Yes | none | 200 `{status:"sent"}` | 404; 502 |

Client DTOs use snake_case for responses (`expiry_date`) and camelCase for requests (`expiryDate`).

---

## 7. Security design

| Concern | Design |
|---|---|
| Authentication | Email + password → bcrypt compare → HS256 JWT (30 days) signed with `JWT_SECRET` |
| Authorisation | `req.userId` from JWT; ownership join on every resource |
| Transport | HTTPS in production; `network_security_config` allows cleartext only for `10.0.2.2` and `localhost` |
| Secrets | Environment variables only |
| Client token storage | SharedPreferences (private mode); recommend EncryptedSharedPreferences/Keystore |
| Session | 30-minute idle timeout on the client; token itself valid 30 days |
| Abuse | Recommend `express-rate-limit` on `/auth/*` and `/*/notify` |
| Input validation | Name, email regex, password length on register; required-field checks on create routes; SQL always parameterised |

---

## 8. Error handling and logging
Server handlers wrap DB work in try/catch, log with `console.error`, and return a generic 500 (502 for SMTP errors). Client sync code catches all exceptions and logs them with `Log.w`, so network errors never block local use. `SyncWorker` returns `Result.retry()` on unexpected exceptions.

## 9. Deployment design

| Component | Deployment |
|---|---|
| Backend | Any Node host (Render, Railway, Fly.io, VPS, or serverless wrapper) with env vars set; `npm run migrate` once and on schema change |
| Database | Managed or self-hosted PostgreSQL; set `PGSSL=true` if required |
| Email | Any SMTP provider |
| Mobile | Build APK/AAB with Gradle; set backend URL in-app (consider a build-time default) |

## 10. Design decisions and rationale

| Decision | Rationale | Trade-off |
|---|---|---|
| Room + AlarmManager as primary reminder path | Works offline and after reboot | Exact-alarm permission needed; OEM battery managers may delay alarms |
| Server email as second channel | Reaches users who disable notifications | Needs 24/7 server and SMTP |
| `email_notified` flag per entry | Prevents duplicate emails | One email per entry per due period; reset only when entry is edited |
| `remoteId` mapping | Simple sync without UUIDs | No conflict resolution or tombstones; deletes made on another device are not pulled |
| JWT only (no refresh) | Minimal complexity | Long-lived token; no server-side revocation |

## 11. Requirements traceability

| SRS | Design element |
|---|---|
| FR-01 to FR-08 | `routes/auth.js`, `middleware/auth.js`, `AppConfig`, `LicenseExpiryApp` session logic |
| FR-10 to FR-14 | `vehicles.js`, `Vehicle`, `LicenseDao` |
| FR-20 to FR-23 | `licenses.js`, `LicenseEntry`, `LicenseViewModel` |
| FR-30, FR-31 | `fitness.js`, `FitnessEntry` |
| FR-40 to FR-43 | `LicenseExpiryScreen`, `VehicleCardItem`, helper functions |
| FR-50 to FR-56 | `AlarmScheduler`, `AlarmReceiver`, `BootReceiver`, `SyncWorker`, `NotificationHelper` |
| FR-60 to FR-65 | `notify.js`, `cron/dailyReminders.js` |
| FR-70 to FR-74 | `SyncRepository`, `SyncWorker` |

---

## 12. Known defects and technical debt

Findings from reading the code. IDs are for tracking; "Sev" is impact on the intended flow.

### 12.1 Defects that break features

| ID | Sev | Location | Issue | Fix |
|---|---|---|---|---|
| D-01 | Critical | `routes/licenses.js` `userOwnsVehicle` | SQL `id = $ 1` (space) is a syntax error | `id = $1` |
| D-02 | Critical | `routes/licenses.js` `userOwnLicense` | Table `licenses_entries` (typo) and `v.user_id = 2` hard-coded instead of `$2` | `license_entries`, `$2` |
| D-03 | Critical | `routes/licenses.js` handlers | Use `req.params.userId` (undefined) instead of `req.userId`; list route uses `req.vehicleId` instead of `req.params.vehicleId` | Use `req.userId`, `req.params.vehicleId` |
| D-04 | Critical | `routes/fitness.js` `userOwnsVehicle` | Same `$ 1` syntax error | `id = $1` |
| D-05 | Critical | `routes/notify.js` | Imports `userOwnsLicense` / `userOwnsFitness` but `licenses.js`/`fitness.js` export only the router (and the licence helper is named `userOwnLicense`); calls throw `TypeError` | Move helpers to a shared module and export them |
| D-06 | Critical | `routes/notify.js` (all three queries) | Selects `v.nickname` (column does not exist); email text uses `license.brand` / `fitness.brand` which is never selected, so emails would read "undefined" even after the query is fixed | Select `v.brand` and use it consistently |
| D-07 | High | Android `RegisterScreen` / `AuthRequest` | Name field collected but `register(email, password)` omits it; server requires `name` ≥ 2 chars, so every registration returns 400 | Add `name` to `AuthRequest` and the call |
| D-08 | High | Android `ApiService` vs `routes/fitness.js` | App calls `/vehicles/{id}/fitnesses` and `/fitnesses/{id}`; server exposes `/fitness` | Align paths |
| D-09 | High | `routes/vehicles.js` DELETE | `pool.query(sql, [[id, userId]])` passes a nested array, so parameters are wrong | `[req.params.id, req.userId]` |
| D-10 | High | `routes/vehicles.js` POST | `vehicle_type` / `vehicle_year` are `NOT NULL` but the route inserts `null` when missing | Default to "Car"/current year or make columns nullable |
| D-11 | High | `routes/notify.js` `sendDueReminders` | Uses a fixed 30-day window; ignores `reminder_days_before`; does not include fitness entries | `expiry_date <= CURRENT_DATE + reminder_days_before`, add fitness query |
| D-12 | Medium | `routes/auth.js` login | Selects only `id,email,password_hash`, then returns `user.name` (undefined) | Select `name` |
| D-13 | Medium | `routes/fitness.js` DELETE | No ownership check (any authenticated user can delete any fitness entry by id) | Call `userOwnsFitness` |
| D-14 | Medium | `routes/licenses.js` PUT | Never validates input; returns 200 with `undefined` body if row vanished; allows client to set `emailNotified` | Validate and drop `emailNotified` from client control |
| D-15 | Medium | `routes/users.js` | `/me` omits `name` | Add to SELECT |

### 12.2 Android issues

| ID | Sev | Issue |
|---|---|---|
| D-20 | High | `BootReceiver` reschedules only licences; fitness alarms are lost after reboot |
| D-21 | High | `AlarmReceiver` uses `licenseId` as notification id; fitness alarms pass −1, so fitness notifications overwrite each other and can collide with other −1 uses |
| D-22 | Medium | `AlarmScheduler.cancelReminder(entry.id)` cancels only the licence request code; fitness alarm (id + 100000) is never cancelled on edit/delete, and a fitness entry's id can cancel an unrelated licence alarm |
| D-23 | Medium | Reminder time is `expiry − N days` at **midnight** while the comment says 9 am; users get a 00:00 notification |
| D-24 | Medium | `deleteVehicle` does not cancel child alarms |
| D-25 | Medium | `pullFromBackend` does not schedule alarms for pulled fitness entries; `syncFitness` ignores an existing `remoteId` (can create duplicates) |
| D-26 | Medium | Edits reset `emailNotified` locally but the update request never sends it, so the server flag stays `true` and no new email is sent |
| D-27 | Medium | Permissions: if Notifications or Exact Alarms are denied the alarm is silently skipped, and the entry is still marked `alarmScheduled = true` |
| D-28 | Medium | Default backend URL is `http://127.0.0.1:3000/` (emulator needs `10.0.2.2`); `LicenseExpiryApp.registerUserWithBackend` is misnamed (it runs `syncAllPending`) |
| D-29 | Low | Hard-coded fallback greeting name "Brandon"; app label is "LicenseTrack" in the manifest but "License Expiry" in `strings.xml` |
| D-30 | Low | `fallbackToDestructiveMigration()` wipes data on schema change; `allowBackup=true` with token in SharedPreferences; token not encrypted |
| D-31 | Low | `LicenseEntry` has no unique `(vehicleId, type)` rule, so duplicate entries per vehicle are allowed; cards show only the earliest licence |
| D-32 | Low | Date picker sets time to 00:00 with leftover millis; relative countdown rounds down, so "8 days away" shows "In 7 days" |

### 12.3 Documentation and tooling

| ID | Sev | Issue |
|---|---|---|
| D-40 | Medium | Old README described a `/notify-expiry` endpoint and API-key flow that no longer exist (replaced in this release) |
| D-41 | Medium | `backend/.env.example` referenced but not committed; `.gitignore` absent |
| D-42 | Medium | No automated tests; no CI |
| D-43 | Low | `index.js` comment says "shared API key" but auth is JWT; `jsonwebtoken` pinned at `^8.5.1` (upgrade to 9.x) |
| D-44 | Low | Auth responses distinguish "Invalid email" vs "Invalid password", which enables account enumeration; use one generic message |

### 12.4 Suggested fix order
1. D-01 to D-06, D-09, D-10 (make the backend actually work).
2. D-07, D-08, D-12 (make the app and backend agree).
3. D-11, D-26, D-20 to D-22 (make reminders correct and complete).
4. D-13, D-44, rate limiting, token storage (hardening).
5. Add tests and CI (D-42), then the proposed features FR-80 to FR-84.

## 13. Future design considerations
- Replace single reminder with a `reminders` table or `reminder_days int[]` (FR-81).
- Add `renewed_at` history to support *Mark as renewed* and an audit trail (FR-80).
- Push notifications (FCM) so reminders survive aggressive OEM battery optimisation.
- Introduce Room migrations and UUID-based sync with tombstones for deletes.
