# LicenseTrack (LicenseExpiryApp)

> Never forget a motor vehicle licence, registration or fitness expiry date again.

LicenseTrack is an Android app with a Node.js backend that stores the expiry dates of your vehicle documents and reminds you **before** they lapse, through on-device notifications and email. It replaces the habit of remembering dates from a one-off email or phone call.

## Background

Renewing a motor vehicle licence normally depends on the owner remembering a date that was communicated once, by email or phone call. Every vehicle has its own dates (registration/licence and certificate of fitness), so the owner must remember each one. A missed date means penalties and driving an unlicensed vehicle.

LicenseTrack keeps every date in one place, groups them by vehicle, colour-codes urgency, and pushes reminders so the owner no longer has to remember.

## Features

- **Vehicle management**: add and delete vehicles (brand, type, year, plate number, notes).
- **Licence tracking**: record a licence (default type *Motor License*) with an expiry date and a custom "remind me N days before" value.
- **Fitness tracking**: record a vehicle's certificate-of-fitness expiry separately from its licence.
- **Dashboard**: summary of vehicles and items expiring within 30 days; per-vehicle card with an *Active* / *Expiring Soon* badge and relative countdown ("In 12 days", "Expired 3 days ago").
- **Local reminders**: exact alarms fire on the device, work offline, and are rescheduled after a reboot.
- **Email reminders**: a server-side daily job emails users about items that are due soon.
- **Accounts and sync**: register or log in with a JWT-secured API; data syncs to PostgreSQL so a new device can pull existing records.
- **Offline-first**: the app is fully usable without an account ("Continue without an account").
- **Auto-logout**: session ends after 30 minutes of inactivity or after the app was killed.

## Architecture

```
┌──────────────────────────────┐        HTTPS + JWT         ┌─────────────────────────────┐
│ Android app (Kotlin/Compose) │ ─────────────────────────► │ Node.js / Express API       │
│  Room (SQLite) · WorkManager │ ◄───────────────────────── │  PostgreSQL · node-cron     │
│  AlarmManager · Retrofit     │                            │  Nodemailer (SMTP)          │
└──────────────┬───────────────┘                            └───────────────┬─────────────┘
               │ local notification                                         │ email
               ▼                                                            ▼
          Vehicle owner                                               Vehicle owner
```

See [`docs/05-SDS.md`](docs/05-SDS.md) for the full design.

## Tech stack

| Layer | Technology |
|---|---|
| Mobile UI | Kotlin 2.0.21, Jetpack Compose, Material 3 |
| Local storage | Room 2.6.1 (SQLite) |
| Background work | WorkManager 2.9.0 (6-hourly sync), AlarmManager (exact alarms) |
| Networking | Retrofit 2.9, OkHttp 4.12, Gson |
| Backend | Node.js, Express 4, `jsonwebtoken`, `bcrypt`, `node-cron`, `nodemailer` |
| Database | PostgreSQL (via `pg`) |
| Build | Gradle (Kotlin DSL), Android Gradle Plugin 8.8.0, `compileSdk`/`targetSdk` 34, `minSdk` 26, Java 17 |

## Repository structure

```
LicenseExpiryApp/
├── app/                               Android application
│   └── src/main/java/com/example/licenseexpiry/
│       ├── LicenseExpiryApp.kt        Application class: session check, periodic sync
│       ├── data/                      Room entities, DAO, repositories, AppConfig
│       ├── network/                   Retrofit ApiService, AuthInterceptor
│       ├── notifications/             AlarmScheduler, receivers, SyncWorker
│       └── ui/                        MainActivity (Compose screens), LicenseViewModel
├── backend/                           Node/Express API
│   ├── index.js                       Server entry point
│   ├── routes/                        auth, users, vehicles, licenses, fitness, notify
│   ├── middleware/auth.js             JWT verification
│   ├── cron/dailyReminders.js         08:00 daily email job
│   └── db/                            pool.js, migrate.js, schema.sql
├── Documentation/                              Requirements, process maps, UAT, SRS, SDS
├── build.gradle.kts · Settings.gradle.kts · gradle.properties
└── README.md
```

## Getting started

### Prerequisites

- Android Studio (Koala or newer) with JDK 17
- Node.js 18+ and npm
- PostgreSQL 13+
- An SMTP account (Gmail app password, SendGrid, Mailgun or any relay)

### 1. Backend

```bash
cd backend
npm install
```

Create `backend/.env` (see [Configuration](#configuration)), then:

```bash
npm run migrate    # creates tables from db/schema.sql
npm start          # http://localhost:3000   (npm run dev for auto-reload)
curl http://localhost:3000/health     # -> {"status":"ok"}
```

### 2. Android app

1. Open the repository root in Android Studio and let Gradle sync.
2. Run the `app` configuration on an emulator or device (API 26+).
3. On the login screen, set the backend URL:
   - Emulator: `http://10.0.2.2:3000/`
   - Physical phone on the same Wi-Fi: add your computer's LAN IP to `app/src/main/res/xml/network_security_config.xml` and use `http://<LAN-IP>:3000/`
   - Production: an `https://` URL (cleartext HTTP is blocked except for `10.0.2.2` and `localhost`).
4. Grant the **Notifications** and **Alarms & reminders** permissions when prompted. Without them, local reminders will not fire.

## Configuration

Backend environment variables (`backend/.env`):

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | e.g. `postgres://user:pass@localhost:5432/license_expiry` |
| `PGSSL` | No | `true` for hosted Postgres that requires SSL |
| `JWT_SECRET` | Yes | Long random string used to sign 30-day tokens |
| `SMTP_HOST` | Yes | SMTP server host |
| `SMTP_PORT` | No | Default `587` |
| `SMTP_SECURE` | No | `true` for port 465 |
| `SMTP_USER` / `SMTP_PASS` | Yes | SMTP credentials |
| `FROM_EMAIL` | No | Sender address; defaults to `SMTP_USER` |
| `PORT` | No | Default `3000` |

> Never commit `.env`. Add it to `.gitignore`.

## API reference

All routes except `/health`, `POST /auth/register` and `POST /auth/login` require `Authorization: Bearer <JWT>`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Liveness check |
| POST | `/auth/register` | Create account. Body: `name`, `email`, `password` (min 8 chars). Returns `token`, `user` |
| POST | `/auth/login` | Body: `email`, `password`. Returns `token`, `user` |
| GET | `/me` | Current user |
| GET / POST | `/vehicles` | List / create vehicles |
| DELETE | `/vehicles/:id` | Delete vehicle (cascades) |
| GET / POST | `/vehicles/:vehicleId/licenses` | List / create licences |
| PUT / DELETE | `/licenses/:id` | Update / delete a licence |
| POST | `/licenses/:id/notify` | Email a reminder for one licence |
| GET / POST | `/vehicles/:vehicleId/fitness` | List / create fitness entries |
| PUT / DELETE | `/fitness/:id` | Update / delete a fitness entry |
| POST | `/fitness/:id/notify` | Email a reminder for one fitness entry |

Example:

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"you@example.com","password":"correct-horse-battery"}'

curl -X POST http://localhost:3000/vehicles/1/licenses \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"licenseType":"Motor License","expiryDate":"2027-03-31","reminderDaysBefore":14}'
```

## How reminders work

1. **On-device**: saving an entry schedules an exact alarm for `expiry − reminderDaysBefore`. `BootReceiver` re-creates alarms after a reboot and `SyncWorker` backfills any that are missing.
2. **Email**: `cron/dailyReminders.js` runs at 08:00 server time and emails owners of unnotified entries expiring within 30 days, then sets `email_notified = true`. Editing an entry resets the flag.

## Testing

Automated tests are not yet in the repository. Manual acceptance tests are in [`docs/03-uat-test-cases.md`](docs/03-uat-test-cases.md). Contributions that add Jest/Supertest (backend) and JUnit/Room tests (Android) are welcome.

## Project status and known issues

The project is under active development. A code review found defects that currently prevent parts of the backend from working. They are fixed-forward items, not design limitations. The headline ones:

- `routes/licenses.js` and `routes/notify.js`: wrong parameter (`req.params.userId`), malformed SQL (`$ 1`, `licenses_entries`, `v.user_id = 2`), un-exported helper functions, and queries for a non-existent `vehicles.nickname` column. Licence CRUD and all email sending fail until fixed.
- Android calls `/fitnesses`, the backend serves `/fitness`.
- The Register screen collects a name but the app never sends it, so the backend's 2-character name check rejects every registration.
- `DELETE /vehicles/:id` passes a nested array to `pool.query`.
- The daily cron ignores each entry's `reminder_days_before` (uses a fixed 30 days) and skips fitness entries.
- `backend/.env.example` is referenced but missing.

The full list with file references is in [`docs/05-SDS.md` §12](docs/05-SDS.md#12-known-defects-and-technical-debt).

## Documentation

| Document | Description |
|---|---|
| [`docs/01-requirements-spec.md`](Documentation/requirements-spec.md) | Short requirement specification |
| [`docs/02-renewal-process-map.md`](Documentation/renewal-process-map.md) | Current vs proposed renewal process |
| [`docs/03-uat-test-cases.md`](Documentation/uat-test-cases.md) | User acceptance test cases |
| [`docs/04-SRS.md`](Documentation/SRS.md) | Software Requirements Specification |


## Contributing

1. Fork the repo and create a branch: `git checkout -b feature/my-change`
2. Keep commits focused and write clear messages.
3. Run the backend locally and verify the affected flow from the UAT document.
4. Open a pull request describing the change and how you tested it.

## Security

- Passwords are hashed with bcrypt (12 rounds); sessions use signed JWTs valid for 30 days.
- Use HTTPS in production. Rotate `JWT_SECRET` if it leaks, and never commit SMTP credentials.
- Consider adding `express-rate-limit` to auth and notify routes.
- Report vulnerabilities privately to the repository owner rather than opening a public issue.

## License

No license file is currently included. Add one (for example MIT) before accepting outside contributions or distributing the app.
