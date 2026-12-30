# Cedarview Teaching Hospital: CRRIRS

Clinical Risk Register and Incident Reporting System (course 603404).
A hospital website with a doctor and staff portal. Python (Flask) and SQLite.
The hospital, staff, patients and events are fictional.

## Run it
You need Python 3.10 or newer.

- **Windows:** double-click `run.bat`
- **macOS or Linux:** `sh run.sh`

Then open http://127.0.0.1:5000. The demo database is created on first start.
To start again with fresh demo data, stop the app and run `python seed.py --reset`.

## Demo accounts (password `demo123`)
| Username | Role |
|---|---|
| dr.lina | Triage reviewer |
| dr.omar, dr.sara | Investigator |
| dr.yousef | Risk officer |
| dr.rania | Department manager |
| dr.khaled, nurse.huda, pharm.tariq | Reporter |
| dr.hana | Executive viewer |
| admin | Administrator |

## Five-minute demo
1. `dr.khaled`: report an incident and note the reference number.
2. `dr.lina`: open it, set severity, choose Formal investigation, assign `dr.omar`.
3. `dr.omar`: save findings and root cause, add an action for `dr.khaled`, send to actions.
4. `dr.khaled`: mark the action Completed.
5. `dr.yousef`: close the case, create a linked risk, then open Trends and Audit trail.

## Features
Public website; incident and near-miss reporting with drafts; severity classification;
five-stage investigation workflow with corrective actions; risk register with 5x5 rating
and incident links; role-based access for seven roles; hash-chained audit trail that the
database refuses to update or delete; trend reports with CSV export and print to PDF;
in-app alerts; user and list administration.

## Not included (needs real hospital infrastructure)
- LDAP staff directory and HIS/EHR connection: accounts are held in the local database.
- Email (SMTP): alerts appear inside the app only.
- HTTPS and encryption at rest: the app runs locally over HTTP. Put it behind a TLS server
  and set `HTTPS=1` before any real deployment.
- Background scheduler: reminders are generated when someone signs in.
- Backups, and load or availability testing.

Set demo mode off (`create_app(demo=False)`) to hide the account list on the sign-in page.
Do not use this with real patient information.

## Tests
`pip install pytest` then `python -m pytest`
