Requirement Specification (Short Form)

Project: LicenseTrack (LicenseExpiryApp) 
Version: 1.0 draft 
Date: 18 December 2026

 1. Problem statement
A vehicle owner learns a licence or fitness expiry date once, from an email or a phone call, and must then remember it unaided. Each vehicle has its own dates, so owners with more than one vehicle must remember several. Forgotten dates lead to late renewals, penalties and driving with expired documents.

2. Goal
Capture each expiry date once, then remind the owner automatically, early enough to renew without penalty.

3. Stakeholders and users
Stakeholder	                                                       Interest
Vehicle owner (primary user)	                                      Never miss a renewal; manage one or more vehicles
Fleet or family manager	                                           Track several vehicles in one place
System administrator	                                              Operate the backend, database and SMTP relay
Licensing authority (external, not integrated)	                    Issues notices and receives renewals

4. Scope
In scope: vehicle records; licence and fitness expiry entries; configurable reminder lead time; on-device notifications; email reminders; account registration/login; cloud sync; offline use.
Out of scope (this release): paying renewal fees; automatic lookup of dates from the licensing authority; iOS; SMS/WhatsApp reminders; document photo storage; multi-user/fleet roles.



5. Functional requirements
ID	               Requirement	                                                                                                       Priority
R1	               The user can register and log in with name, email and password.	                                                   Must
R2	               The user can use the app without an account; data stays on the device.                	                            Must
R3	               The user can add, view and delete vehicles (brand, type, year, plate, notes).         	                            Must
R4	               The user can add, edit and delete a licence entry (type, expiry date, reminder days) per vehicle.	                 Must
R5	               The user can add, edit and delete a fitness entry (expiry date, reminder days) per vehicle.                       	Must
R6	               The app fires a local notification on expiry − reminderDays without network access.	                               Must
R7	               Local reminders are restored after device reboot.	                                                                 Must
R8	               The backend emails the owner when an entry is due, once per due period.	                                           Must
R9	               The dashboard shows vehicle count, count expiring within 30 days, and per-vehicle status with relative countdown.	 Should
R10              	Local data syncs to the server and can be pulled onto a new device after login.	                                   Should
R11              	Editing an entry re-arms its reminders.	                                                                           Should
R12	              The user can mark an entry as renewed and enter the new expiry date in one step.	                                  Could (proposed)
R13	              Multiple reminders per entry (for example 30, 7 and 1 days before).	                                               Could (proposed)
R14	              Deep link from a reminder to the licensing authority's renewal page.	                                              Could (proposed)

6. Non-functional requirements
ID	               Requirement
N1	               Security: passwords hashed (bcrypt); API protected by JWT; users can only access their own data; HTTPS in production.
N2	               Reliability: reminders must work offline; a failed sync must not lose local data.
N3	               Usability: adding a vehicle and its first expiry date should take under 2 minutes.
N4	               Compatibility: Android 8.0 (API 26) and above.
N5	               Performance: list screens render in under 1 s for up to 50 vehicles; API responds in under 500 ms at p95 under normal load.
N6	               Privacy: only data the user enters (and account email) is stored; no third-party analytics.

7. Assumptions and constraints
•	The user can supply the expiry date from the notice or certificate they received.
•	The device grants notification and exact-alarm permissions.
•	An SMTP relay and PostgreSQL instance are available for the backend.
•	Jamaican context: registration renewal requires valid fitness and insurance certificates; the app tracks the licence/registration and fitness dates (insurance can be added as another licence type).

8. Success criteria
•	100% of entries with a future expiry produce a local reminder at the configured lead time.
•	An email reminder is sent for every due entry within 24 hours of becoming due.
•	In UAT, at least 90% of testers complete "add vehicle → add licence → receive reminder" without help.
