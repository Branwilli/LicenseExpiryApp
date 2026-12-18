Software Requirements Specification (SRS)
Product: LicenseTrack (repository: LicenseExpiryApp)
Version: 1.0 
Date: 18 December 2026
Format: Based on IEEE 29148 / 830 structure
_________________________________________
1. Introduction

1.1 Purpose
This document specifies the requirements of LicenseTrack, an Android application and companion backend that tracks motor vehicle licence and fitness expiry dates and reminds the owner before they lapse. It is written for developers, testers, and the business owner.

1.2 Scope
LicenseTrack removes the need for a driver to remember expiry dates communicated once by email or phone. It records the dates per vehicle and sends reminders by on-device notification and by email. It does not process renewal payments or contact the licensing authority.

1.3 Definitions
Term	                    Meaning
Licence entry	            An expiry record of a given licence type (default "Motor License") for one vehicle
Fitness entry	            An expiry record for a vehicle's certificate of fitness
Reminder lead time	      reminderDaysBefore: days before expiry that a reminder fires (default 7)
Local data	              Records stored in the on-device Room (SQLite) database
Remote data	              Records stored in the backend PostgreSQL database
JWT	                      JSON Web Token used for API authentication
UAT	                      User Acceptance Testing

1.4 References
README.md; requirements-spec.md; renewal-process-map.md; uat-test-cases.md; SDS.md.

1.5 Overview
Section 2 describes the product context; Section 3 lists specific requirements; Section 4 covers data; Section 5 lists quality attributes; Appendix A is the traceability matrix.
________________________________________
2. Overall description

2.1 Product perspective
A two-part system: (1) an Android client with an offline-first local database, and (2) a REST backend with a PostgreSQL database, a daily scheduler and an SMTP email gateway. The client works alone; the backend adds cross-device sync and email reminders.

flowchart LR
    U([Vehicle owner]) --> APP[Android app]
    APP <-->|REST + JWT| API[Express API]
    API <--> DB[(PostgreSQL)]
    API --> CRON[Daily cron 08:00]
    CRON --> SMTP[SMTP relay]
    SMTP --> U
    APP -->|alarm| U

2.2 Product functions (summary)
Account management · vehicle management · licence and fitness tracking · dashboard and status · local reminders · email reminders · synchronisation · session security.

2.3 User classes
User	                Characteristics
Vehicle owner	        Non-technical; owns one or more vehicles; uses a smartphone
Administrator	        Deploys and monitors the backend; manages SMTP and database credentials

2.4 Operating environment
•	Client: Android 8.0 (API 26) or newer; targets API 34.
•	Server: Node.js with Express 4; PostgreSQL; outbound SMTP access.
•	Network: HTTPS in production; cleartext HTTP only to 10.0.2.2 and localhost for development.

2.5 Constraints
•	Local alarms require the notification permission (Android 13+) and exact-alarm permission (Android 12+).
•	Exact alarms are cleared by reboot and must be recreated.
•	The email job relies on the server clock/timezone ("08:00 server time").
•	A single shared database schema; no multi-tenancy beyond per-user ownership.

2.6 Assumptions and dependencies
The user supplies correct expiry dates; an SMTP provider and PostgreSQL are available; the Android system delivers broadcast alarms reliably.
________________________________________
3. Specific requirements
Priority: 
M Must, 
S Should, 
C Could 

Status reflects the code at the review commit: Implemented, Partial, Defective, or Proposed.

3.1 Account and session management
ID	      Requirement	                                                                                            Pri	    Status
FR-01	    The system shall let a user register with name (≥ 2 chars), a valid email and a password (≥ 8 chars).	  M	      Defective: app does not send the name, so the server rejects registration
FR-02	    The system shall reject registration when the email already exists (HTTP 409).	                        M	      Implemented (server)
FR-03	    The system shall store passwords only as bcrypt hashes (12 rounds).	                                    M	      Implemented
FR-04	    The system shall let a registered user log in and receive a JWT valid for 30 days.	                    M	      Implemented
FR-05	    The app shall attach the JWT to every API request.	                                                    M	      Implemented
FR-06	    The app shall allow use without an account; reminders shall work locally.	                              M	      Implemented
FR-07	    The app shall end the session (clear token) after 30 minutes of inactivity or if the app was not        S	      Implemented
          closed cleanly. Local data shall be retained.	                                                          
FR-08	    The user shall be able to log out from Settings.	                                                      S	      Implemented
FR-09	    The user shall be able to set the backend URL; a trailing "/" is added automatically.	                  S	      Implemented

3.2 Vehicle management
ID	      Requirement	                                                                                            Pri	    Status
FR-10	    The user shall add a vehicle with brand and plate number (required) and type, year, notes (optional;    M	      Implemented (app); server requires type/year non-null
          defaults "Car" and "2024").	                                                                            
FR-11	    The app shall list vehicles sorted by brand ascending.	                                                 S	      Implemented
FR-12	    The user shall delete a vehicle; its licence and fitness entries shall be deleted with it.	             M	      Partial: local cascade works; server delete defective; alarms not cancelled
FR-13	    The system shall prevent a user accessing another user's vehicles.	                                     M	      Partial: vehicles routes filter by user; licence routes defective
FR-14	    The user shall be able to edit a vehicle.	                                                               C	      Not implemented in UI (DAO supports it)

3.3 Licence entries
ID	      Requirement	                                                                                             Pri	      Status
FR-20	    The user shall add a licence entry to a vehicle: type (default "Motor License"),                          M	        Implemented (app)
          expiry date (required), reminder lead time (default 7 days).	                                            
FR-21	    The user shall edit a licence entry; editing shall reset its notified flag and reschedule its alarm.	    M	        Implemented (app); server update defective
FR-22	    The user shall delete a licence entry; its alarm shall be cancelled.	                                    M	        Implemented (app); server delete defective
FR-23	    The system shall list a vehicle's licence entries ordered by expiry date ascending.	                      M	        Implemented (app); server list defective

3.4 Fitness entries
ID	      Requirement	                                                                                              Pri	      Status
FR-30	    The user shall add, edit and delete a fitness entry per vehicle with expiry date and                       M	      Implemented (app); app and server routes do not match (/fitnesses vs /fitness)
          reminder lead time (default 7).	                                                                           
FR-31	    Fitness entries shall be reminded in the same way as licences (local and email).	                         M	      Partial: local alarm yes (not restored after reboot); daily email job excludes fitness

3.5 Dashboard
ID	      Requirement	                                                                                              Pri	      Status
FR-40	    The home screen shall show a time-of-day greeting, the number of vehicles, and the number of              S	        Implemented
          entries expiring within 30 days (including already expired).	                                          
FR-41	    Each vehicle card shall show brand, plate, type, year, latest licence and fitness expiry, and             S	        Implemented
          a badge Active or Expiring Soon (any item ≤ 30 days).
FR-42	    Expiry countdown shall be expressed in relative terms (today, N days, months, years,                      S	        Implemented
          "Expired N days ago") and coloured red (expired), amber (≤ 30 days) or green.	S	Implemented
FR-43	    An empty state shall be shown when no vehicles exist.	                                                    C	        Implemented

3.6 Local reminders
ID	      Requirement	                                                                                              Pri	      Status
FR-50	    When an entry is saved, the app shall schedule an exact, doze-tolerant alarm for expiry                   M	        Implemented
          − reminderDaysBefore.	
FR-51	    When the alarm fires, the app shall show a high-importance notification naming the vehicle and            M	        Implemented
          the entry type.	
FR-52	    After device reboot, the app shall reschedule all alarms.	M	Partial: licences only
FR-53	    A periodic worker (every 6 hours, network required) shall schedule alarms for entries lacking one.	      S	        Implemented
FR-54	    If a reminder time is already past, the reminder shall fire immediately.	                                S	        Implemented (AlarmManager behaviour)
FR-55	    The app shall request Notification and Exact Alarm permissions and inform the user if denied.	            S	        Partial: requested, no explanation if denied
FR-56	    Licence and fitness notifications shall have distinct IDs.	                                              S	        Defective: fitness uses ID −1

3.7 Email reminders (backend)
ID	      Requirement	                                                                                              Pri	      Status
FR-60	    A scheduled job shall run daily at 08:00 server time and email the owner of every entry that is not       M	        Defective: queries reference a non-existent column
          yet notified and is due.	
FR-61	    "Due" shall mean expiry_date ≤ today + reminder_days_before for that entry.	                              M	        Deviation: fixed 30-day window used
FR-62    	After a successful send the system shall set email_notified = true.	                                      M	        Implemented (logic)
FR-63	    An authenticated user shall be able to trigger a reminder email for one of their licence or               C	        Defective
          fitness entries.	
FR-64	    The email shall state the entry type, vehicle and expiry date (YYYY-MM-DD).	                              M	        Defective: vehicle name field undefined
FR-65	    Email send failures shall not abort the batch and shall be logged.	                                      S	        Implemented

3.8 Synchronisation
ID	      Requirement	                                                                                              Pri	      Status
FR-70	    When logged in, new vehicles, licences and fitness entries shall be pushed to the server and              S	        Implemented (client)
          the returned server ID saved locally (remoteId).	
FR-71	    A periodic job shall push any unsynced records created offline.	                                          S	        Implemented
FR-72	    After login, the app shall pull the user's server records and merge them by remoteId, scheduling          S	        Partial: no alarms for pulled fitness entries
          alarms for newly pulled licences.	                                                                        
FR-73	    Edits and deletes of synced records shall be propagated to the server.	                                  S	        Implemented (client); vehicle edits not propagated
FR-74	    Sync failures shall not affect local data.	                                                              M	        Implemented (failures logged and swallowed)

3.9 Proposed requirements (not yet implemented)
ID	      Requirement	                                                                                              Pri
FR-80	    A Mark as renewed action that asks for the new expiry date and re-arms reminders.	                        S
FR-81	    Multiple reminders per entry (e.g. 30, 7, 1 days before).	                                                C
FR-82	    A reminder shall open the app on tap, and may link to the licensing authority's renewal page.	            C
FR-83	    Password reset by email.	                                                                                S
FR-84	    Insurance and other document types with presets.	                                                        C
________________________________________
4. External interface requirements

4.1 User interface
Single-activity Jetpack Compose app, Material 3, light theme with primary blue #2563EB. Screens: Login, Register, Home (dashboard + vehicle cards), Settings; dialogs for Add vehicle, Add/Edit licence, Add/Edit fitness. Date entry uses the platform date picker.

4.2 Software interfaces
Interface	Detail
REST API	JSON over HTTP(S); Bearer JWT; see SDS §6
PostgreSQL	Tables users, vehicles, license_entries, fitness_entries
SMTP	Nodemailer transport configured by environment variables
Android OS	AlarmManager, WorkManager, NotificationManager, BOOT_COMPLETED broadcast

4.3 Hardware interfaces
None beyond a standard Android phone.

4.4 Communications
HTTPS (TLS) required outside development. Hosted PostgreSQL may require PGSSL=true.
________________________________________
5. Data requirements

5.1 Logical entities
Entity	Key attributes
User	id, name, email (unique), password hash, created at
Vehicle	id, user, brand, type, year, plate number, owner notes
Licence entry	id, vehicle, licence type, expiry date, reminder days, email notified
Fitness entry	id, vehicle, expiry date, reminder days, email notified
Local-only attributes: alarmScheduled, remoteId; dates are stored locally as epoch milliseconds at midnight.

5.2 Retention
Deleting a user deletes their vehicles and entries (cascade). No retention policy for logs or sent emails is defined.

5.3 Data protection
Personal data comprises name, email and vehicle plate numbers. The auth token is stored in plain SharedPreferences and Android allowBackup is on; both should be reviewed (see SDS §12).
________________________________________
6. Non-functional requirements
ID	    Category	          Requirement
NFR-01	Security	          All non-auth endpoints require a valid JWT; ownership checked on every resource.
NFR-02	Security	          Secrets (JWT_SECRET, SMTP, DB URL) only via environment; never committed.
NFR-03	Security	          Auth and notify endpoints should be rate-limited.
NFR-04	Reliability	        Reminders function with no connectivity.
NFR-05	Reliability	        The daily job logs failures and continues with the remaining entries.
NFR-06	Performance	        API p95 latency under 500 ms; vehicle list renders within 1 s for 50 vehicles.
NFR-07	Usability	          Core flow (add vehicle → add licence) completes in under 2 minutes for a new user.
NFR-08	Compatibility	      Android 8.0+; screen sizes phone and small tablet.
NFR-09	Maintainability	    Backend and client covered by automated tests; schema changes via migrations (currently destructive on the client).
NFR-10	Accessibility	      Icons carry content descriptions; text meets contrast guidelines.
NFR-11	Portability	        Backend deployable on any Node host with Postgres.
________________________________________
Appendix A: Traceability
Business requirement (spec)	 SRS requirements	  UAT cases
R1 Accounts	                 FR-01 to FR-05	    UAT-02, 03, 04
R2 Offline use	             FR-06, FR-74	      UAT-05
R3 Vehicles	                 FR-10 to FR-14	    UAT-08, 09, 10
R4 Licence entries	         FR-20 to FR-23	    UAT-01, 12 to 16
R5 Fitness entries	         FR-30, FR-31	      UAT-11, 17, 19
R6, R7 Local reminders	     FR-50 to FR-56	    UAT-01, 14, 17 to 19
R8 Email reminders	         FR-60 to FR-65	    UAT-01
R9 Dashboard	               FR-40 to FR-43	    UAT-01
R10 Sync	                   FR-70 to FR-74	    UAT-20, 21
R11 Edit re-arms	           FR-21	            UAT-15
R12 to R14 Proposed	         FR-80 to FR-82	    not yet testable

