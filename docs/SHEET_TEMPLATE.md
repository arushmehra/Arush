# Google Sheet Template

## Tab name

```
Leads
```

## Column order (row 1 — exact)

```
A  Company Name
B  Email
C  Assigned Account
D  Email Status
E  First Email Sent Date
F  Follow Up 1 Status
G  Follow Up 1 Date
H  Follow Up 2 Status
I  Follow Up 2 Date
J  Reply Status
K  Bounce Status
L  Duplicate Status
M  Last Activity
N  Notes
```

## Status values (cheat sheet)

| Column            | Allowed values                          |
|-------------------|-----------------------------------------|
| Email Status      | `Sent`, `Failed`, `Skipped`, blank      |
| Follow Up 1 Status| `Sent`, `Skipped`, blank                |
| Follow Up 2 Status| `Sent`, `Skipped`, blank                |
| Reply Status      | `Replied`, blank                        |
| Bounce Status     | `Bounced`, blank                        |
| Duplicate Status  | `Unique`, `Duplicate`, blank            |

## Sample seed rows

Paste these as rows 2–6 to test (replace `you+test@yourdomain.com`
with an inbox you control so you can test the reply path):

```
Acme Corp,you+test@yourdomain.com,,,,,,,,,,,,
Globex Inc,does-not-exist-asdf-9999@gmail.com,,,,,,,,,,,,
Initech,founder@initech-fake-domain-xyz.com,,,,,,,,,,,,
Stark Industries,you+test@yourdomain.com,,,,,,,,,,,,    ← will be flagged Duplicate
Wayne Enterprises,bruce@wayne.test,,,,,,,,,,,,
```

Row 1 (`Acme Corp`) → first send works.
Row 2 (`Globex Inc`) → bounces. `Bounce Status = Bounced`.
Row 4 (`Stark`) → same email as row 1. `Duplicate Status = Duplicate`,
no email sent.
Row 5 (`Wayne`) → invalid TLD-ish; will likely bounce.

## Formatting tips

- Date columns are written as ISO 8601 strings (e.g.
  `2026-05-26T17:31:08.412Z`). You can format the column as plain text
  in Google Sheets to keep them human-readable.
- The `Notes` column may contain a `tid:<threadId>` prefix written by
  the workflow. Don’t delete it — that is what makes follow-ups land in
  the same Gmail thread. You can append your own notes after a `|`:
  `tid:18f9a2c... | Met at Saastr`.
- Conditional formatting suggestions (purely cosmetic):
  - `Reply Status = Replied`   → green background
  - `Bounce Status = Bounced`  → red background
  - `Duplicate Status = Duplicate` → grey strikethrough
