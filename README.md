# MIMT Faculty Portal (Starter Demo)

Owner: Pankaj Sharma

## Included
- Responsive Hindi-first portal interface
- Demo Admin and two faculty accounts
- Duty assignment, exam schedule, faculty requests, and attendance demo screens
- Browser-local demo storage

## Demo logins
All three demo accounts use the temporary demo password `demo123`:
- Admin: `admin`
- वंश शर्मा: `2.1`
- जितेन्द्र शर्मा: `2.2`

## Important limitations
This is a front-end prototype only. It is **not production-ready**:
- Data is stored only in the current browser's local storage and is not shared across devices.
- Demo passwords are not secure authentication.
- Faculty access restrictions are only simulated in the interface.
- GPS geofencing, real WhatsApp/SMS, backups, audit logs, and server-side authorization are not implemented.
- Do not enter real faculty personal data or use this demo for official attendance.

## Deploy as a static preview
Upload `index.html` to the GitHub repository. On Render, create a **Static Site**, connect this repository, and use the repository root as the publish directory. No build command is needed.

For production, add a secure backend and database (for example, Supabase) with password hashing, row-level access controls, admin-only management, and verified backups before using real records.
