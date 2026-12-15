# Women in Tech (WIT)

A secure Form 34A verification and parallel tally platform with role-based workflow, electoral location assignment, dynamic candidate results, administrative controls, audit logging, and production database schemas.

## Important notice

WIT is an independent verification platform. It is not affiliated with, endorsed by, or part of the Independent Electoral and Boundaries Commission (IEBC) of Kenya. It does not declare official election results.

## Main features

- Public user registration and login.
- User roles and workflow: **Intake → Review → Approval**.
- Registration assigns each user to a County, Constituency, and Polling Station.
- The user's assigned polling station is automatically used when submitting Form 34A data.
- Users cannot change their assigned station during submission.
- Dynamic candidate entry: users enter the candidate names exactly as shown on the Form 34A.
- Multiple candidate rows can be added.
- Form 34A image/document upload.
- Submission status and workflow tracking.
- Candidate progress and aggregate reporting.
- Separate administrator login and administration console.
- Admin management of users, roles, submissions, locations, reports, audit records, and security logs.
- County → Constituency → Polling Station dependent location data.
- Light/dark theme support.
- SHA-256 file hashing and hash-linked audit records.
- Rate limiting, Helmet security headers, secure sessions, password hashing, upload validation, and path traversal protection.
- MySQL and PostgreSQL production schemas are included in `production-database/`.

## Project structure

```
.
├── server.js
├── database.js
├── adminAuth.js
├── audit.js
├── ocr.js
├── middleware/
├── data/
│   ├── electoral_locations.json
│   ├── location_overrides.json
│   └── store.json
├── public/
│   ├── index.html
│   ├── admin.html
│   ├── css/
│   ├── js/
│   └── uploads/
├── production-database/
│   ├── mysql/
│   └── postgresql/
├── package.json
└── README.md
```

## Requirements

- Node.js 18+
- npm

## Run locally

```bash
npm install
npm start
```

Then open:

`http://localhost:3000`

For development, the current MVP uses JSON storage in `data/store.json`. Do not commit real user data, passwords, uploaded forms, or production secrets.

## User registration

A normal user registers through the public registration page.

The registration captures the user's account information and electoral assignment:

1. County
2. Constituency
3. Polling Station

After login, the assigned station is automatically associated with the user's Form 34A submission.

The user should not be able to submit results for a different polling station.

## Form 34A submission

An Intake user:

1. Logs in.
2. Opens the submission dashboard.
3. Sees the polling station assigned during registration.
4. Enters candidate names exactly as shown on the Form 34A.
5. Enters the corresponding vote totals.
6. Adds additional candidate rows where necessary.
7. Enters rejected votes where applicable.
8. Uploads the Form 34A evidence.
9. Submits the record.

The workflow then moves through:

**Intake → Review → Approval**

## Candidate data

Candidate names are not hard-coded into the submission interface. The user supplies the names shown on the submitted Form 34A.

Candidate progress is derived from submitted records rather than from fixed candidate names.

## Administration

The administrator console provides operational management for:

- Users and roles
- Submissions
- Electoral locations
- Candidate progress
- Reports and printing
- Audit chain
- Security logs

The public registration page does not expose an administrator link.

## Electoral location data

The project includes the supplied electoral location dataset in:

`data/electoral_locations.json`

The current dataset contains 290 constituency codes (001–290) and 45,894 polling-station records for those constituencies. DIASPORA (291) and PRISONS (292) are excluded from the normal 290-constituency registration selector.

Administrator-added locations are stored in:

`data/location_overrides.json`

## Production database

The project includes production database preparation files for both database engines:

- `production-database/mysql/`
- `production-database/postgresql/`

These contain schema, indexes, seed/admin guidance, and setup documentation.

For a multi-user production deployment, use PostgreSQL or MySQL rather than the JSON MVP store.

## Security

The application includes:

- bcrypt password hashing
- secure session cookies
- session regeneration during login
- Helmet security headers
- rate limiting
- input validation and sanitisation
- upload type and size restrictions
- path traversal protection
- SHA-256 uploaded-file hashes
- hash-linked audit records
- security event logging
- role-based access control

## Production deployment

Before public deployment:

1. Use PostgreSQL or MySQL.
2. Set a strong random session secret.
3. Use HTTPS.
4. Put Node.js behind Nginx, Caddy, or another hardened reverse proxy.
5. Use persistent protected storage for uploaded Form 34A files.
6. Configure database backups.
7. Configure monitoring and logging.
8. Change all initial/default credentials.
9. Do not commit `.env`, passwords, production data, or uploaded forms.
10. Perform legal and operational review before real election-related use.

## Included archive

The repository also contains the source-only project archive:

`WIT-registration-system-production-v2-source.zip`

The archive excludes `node_modules`, local JSON runtime data, uploaded files, logs, and environment secrets. Run `npm install` after extracting it.

## Licence

MIT
