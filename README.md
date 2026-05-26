# Cold Email Outbound — n8n + Google Sheets + Gmail

Production-grade cold email outreach system. Five rotating Gmail
accounts, two automated follow-ups, reply detection, bounce handling,
deduplication, and human-like sending patterns. All driven from one
Google Sheet.

## What's in this repo

```
.
├── README.md                          ← you are here
├── docs/
│   ├── ARCHITECTURE.md                ← full system design
│   ├── SETUP.md                       ← step-by-step deployment
│   └── SHEET_TEMPLATE.md              ← Google Sheet structure
├── templates/
│   └── email-templates.md             ← first / FU1 / FU2 copy
└── workflows/
    ├── 01-main-sender.json            ← importable n8n workflow
    ├── 02-reply-detector.json         ← importable n8n workflow
    └── 03-bounce-detector.json        ← importable n8n workflow
```

## What it does

| Capability                       | Where it's implemented                              |
|----------------------------------|-----------------------------------------------------|
| Read leads from Google Sheets    | `01-main-sender.json` → `Read Sheet`                |
| Detect & flag duplicates         | `01-main-sender.json` → `Dedupe + Validate`         |
| 5-account Gmail rotation         | `01-main-sender.json` → `Account Allocator` + Switch|
| First email                      | `01-main-sender.json` (stage = `first`)             |
| Follow-up 1 (after 2 days)       | `01-main-sender.json` (stage = `fu1`)               |
| Follow-up 2 (after 3 more days)  | `01-main-sender.json` (stage = `fu2`)               |
| Same-account follow-ups          | `Switch by Account` reads `Assigned Account` column |
| Threaded follow-ups (Re: …)      | `Notes` column stores `tid:<threadId>`              |
| Reply detection                  | `02-reply-detector.json` (Gmail Trigger × 5)        |
| Bounce detection (hard + soft)   | `03-bounce-detector.json`                           |
| Stop sequence on reply / bounce  | `Build Queues` filters rows out                     |
| Daily cap per Gmail account      | `Account Allocator` (default 30/day)                |
| Human-like delays                | `Human Delay (Compute)` + `Wait` node               |
| Business hours only              | `Business Hours Gate` (Mon-Fri, configurable)       |
| Email regex validation           | `Dedupe + Validate`                                 |
| Retry on transient errors        | All Gmail / Sheets nodes (`retryOnFail = true`)     |
| Failure logging                  | Sheet `Notes` column gets `SEND_ERROR:` / `BOUNCE:` |

## Quick start

1. Create the Google Sheet → see [`docs/SHEET_TEMPLATE.md`](docs/SHEET_TEMPLATE.md).
2. Configure 1× Google Sheets and 5× Gmail credentials in n8n with the
   exact names listed in [`docs/SETUP.md`](docs/SETUP.md#3-configure-n8n-credentials).
3. Import the three workflow JSON files (`workflows/`).
4. Open the `Config` node in each workflow and paste your sheet ID,
   timezone, and the 5 sending email addresses.
5. Activate `02 - Reply Detector`, then `03 - Bounce Detector`, then
   `01 - Main Sender`.
6. Add leads to the sheet. The system runs every hour during business
   hours, sending first emails plus due follow-ups, with randomized
   2.25 s – 16.25 s gaps between sends.

## Deliverability checklist

Even the best workflow will land in spam without these:

- SPF, DKIM, DMARC published on every sending domain.
- Each Gmail account warmed up to ≥ 30 organic sends/day.
- `appendAttribution = false` on Gmail Send (already set in JSON).
- One opt-out line in the first email (built into the template).
- Plain text only, no images, no tracking pixels, no link shorteners.
- Daily cap respected by `Account Allocator`.

Full guidance: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md#7-deliverability-protections-built-in).

## Architecture in one diagram

```
                       ┌─────────────────────────────┐
                       │   Google Sheet (Leads DB)   │
                       └──────────────┬──────────────┘
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
   ┌──────────▼──────────┐ ┌──────────▼──────────┐ ┌──────────▼──────────┐
   │ 01 Main Sender      │ │ 02 Reply Detector   │ │ 03 Bounce Detector  │
   │ (cron, hourly)      │ │ (Gmail Trigger × 5) │ │ (Gmail Trigger × 5) │
   └─────────────────────┘ └─────────────────────┘ └─────────────────────┘
```

## Scaling

- Add more Gmail accounts: see [SETUP §9](docs/SETUP.md#9-adding-a-6th-gmail-account).
- Multiple campaigns: duplicate the sheet + `01-main-sender.json`.
- Beyond ~5k active leads: swap Google Sheets nodes for Postgres.
- See [ARCHITECTURE §9](docs/ARCHITECTURE.md#9-scaling-recommendations).
