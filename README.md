# Women in Tech (WIT)

Independent citizen Form 34A verification and parallel tally platform.

**Legal notice**

Women in Tech (WIT) is not affiliated with, endorsed by, or part of the Independent Electoral and Boundaries Commission (IEBC) of Kenya. It does not declare election results and has no official status. Official results are determined solely by the IEBC under the Constitution and electoral laws of Kenya.

## Workflow

The system uses separate operational accounts for:

**Intake → Review → Approval**

- **Intake user:** registers with County, Constituency and Polling Station, uploads the Form 34A, enters candidate names and vote totals, and tracks/downloads their own submission.
- **Review user:** receives only submissions waiting for Review, downloads the original Form 34A, verifies the entered information, and sends the submission to Approval.
- **Approval user:** receives only submissions waiting for Approval, downloads the Form 34A, then approves or rejects the verified submission.
- **Administrator:** creates and manages Intake, Review and Approval users, manages locations, reports, printing, audit records and security logs.

Every role is enforced server-side. Intake accounts cannot access Review/Approval queues, Review cannot approve directly, and Approval cannot act on records that have not reached the Approval stage.

## Form 34A

- Form 34A evidence upload supports image/document attachments.
- Device-camera capture is supported for Form 34A evidence (HTTPS required in production).
- Form 34A files can be downloaded by authorized workflow users and administrators.
- Intake users can download their own submitted forms.
- The public results workspace can expose submitted form download links according to the configured publication policy.
- Candidate names are entered dynamically exactly as shown on the Form 34A; candidates are not hard-coded.

## Registration and station assignment

Public registration creates an Intake account and locks the user to the selected:

1. County
2. Constituency
3. Polling Station

The Form 34A submission page automatically uses that registered station. The user cannot change the station at submission time, and the server validates the assignment.

## Security

- bcrypt password hashing
- secure HttpOnly/SameSite session cookies
- session regeneration on login
- Helmet security headers
- request rate limiting
- input sanitisation and length limits
- upload type and size restrictions
- path traversal protection
- SHA-256 file hashing
- security event logging
- hash-linked audit trail
- role-based access control

## Requirements

- Node.js 18+
- npm

## Run locally

```bash
npm install
npm start
```

Then open `http://localhost:3000`.

The local MVP uses JSON storage in `data/store.json`. Uploaded Form 34A files are stored under `public/uploads/`.

## Electoral location data

The project uses the supplied polling-station dataset for dependent registration selectors:

County → Constituency → Polling Station

The current supplied dataset contains 290 constituency codes (001–290) and 45,894 polling-station records for those constituencies. DIASPORA (291) and PRISONS (292) are excluded from the normal 290-constituency selector.

The large dataset is also packaged as `data/electoral_locations.json.gz`; `server.js` automatically uses the uncompressed JSON when present and falls back to the compressed copy.

## Production database

Production database preparation files are included for:

- MySQL
- PostgreSQL

They cover users, roles, submissions, locations, candidates, workflow history, audit/security records, reporting and indexes.

For a multi-user production deployment, use a real database rather than the JSON MVP store.

## Important production notes

Use HTTPS, a strong random session secret, protected persistent storage for uploaded Form 34A files, database backups, monitoring and proper legal/operational review before any real election-related use.

## Licence

MIT
