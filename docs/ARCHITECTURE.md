# Cold Email Outbound System — Architecture

A production-grade, agency-style cold email outreach system built in n8n.
Optimized for **deliverability**, **scaling**, and **safe sending** across
multiple Gmail accounts.

---

## 1. High-level architecture

The system is split into **three independent n8n workflows** that share one
Google Sheet as the source of truth. Splitting them is intentional:

- The sender is **batch / cron-driven** (predictable load).
- The reply and bounce detectors are **event-driven** (Gmail Triggers).
- They scale and fail independently. A reply-watcher crash does not stop sending.

```
                       ┌─────────────────────────────┐
                       │   Google Sheet (Leads DB)   │
                       │   one row = one prospect    │
                       └──────────────┬──────────────┘
                                      │ read / update
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
   ┌──────────▼──────────┐ ┌──────────▼──────────┐ ┌──────────▼──────────┐
   │ 01 Main Sender      │ │ 02 Reply Detector   │ │ 03 Bounce Detector  │
   │ Schedule trigger    │ │ Gmail Trigger × 5   │ │ Gmail Trigger × 5   │
   │ Dedup + rotate      │ │ (one per account)   │ │ (mailer-daemon)     │
   │ First / FU1 / FU2   │ │ Marks Reply Status  │ │ Marks Bounce Status │
   │ Human-like delays   │ │ Stops sequence      │ │ Stops sequence      │
   └─────────────────────┘ └─────────────────────┘ └─────────────────────┘
              │                       │                       │
              └────────── all 3 use 5 Gmail OAuth2 creds ──────┘
                          (Gmail Account 1 … Gmail Account 5)
```

---

## 2. Google Sheet schema (source of truth)

Single sheet, single tab named `Leads`. Columns must be in this exact order
so the workflows can address them by name:

| # | Column | Type | Written by |
|---|--------|------|-----------|
| 1  | Company Name           | string    | user      |
| 2  | Email                  | string    | user      |
| 3  | Assigned Account       | string    | sender    |
| 4  | Email Status           | enum      | sender / bounce |
| 5  | First Email Sent Date  | ISO date  | sender    |
| 6  | Follow Up 1 Status     | enum      | sender    |
| 7  | Follow Up 1 Date       | ISO date  | sender    |
| 8  | Follow Up 2 Status     | enum      | sender    |
| 9  | Follow Up 2 Date       | ISO date  | sender    |
| 10 | Reply Status           | enum      | reply detector |
| 11 | Bounce Status          | enum      | bounce detector |
| 12 | Duplicate Status       | enum      | sender    |
| 13 | Last Activity          | ISO date  | all       |
| 14 | Notes                  | string    | sender (threadId) + user |

### Status enums

- `Email Status`        → `Sent`, `Failed`, `Skipped`, `` (blank = pending)
- `Follow Up 1 Status`  → `Sent`, `Skipped`, ``
- `Follow Up 2 Status`  → `Sent`, `Skipped`, ``
- `Reply Status`        → `Replied`, ``
- `Bounce Status`       → `Bounced`, ``
- `Duplicate Status`    → `Unique`, `Duplicate`, ``

The `Email` column is the **primary key** for all updates
(`Google Sheets → appendOrUpdate → matchOn = Email`).

The `Notes` column stores Gmail `threadId` as `tid:<THREAD_ID> | <user notes>`
so follow-ups are sent in the same thread (much higher reply rates).

---

## 3. Gmail rotation logic

Five Gmail OAuth2 credentials are configured in n8n with the names:

```
Gmail Account 1   →   gmail1@gmail.com
Gmail Account 2   →   gmail2@gmail.com
Gmail Account 3   →   gmail3@gmail.com
Gmail Account 4   →   gmail4@gmail.com
Gmail Account 5   →   gmail5@gmail.com
```

### Assignment rules

1. **First email**: account is chosen by a `Code` node that picks the
   account with the **fewest emails sent today** (least-loaded round-robin).
   Ties are broken randomly. The chosen account is written into
   `Assigned Account`.

2. **Follow-ups**: workflow reads `Assigned Account` from the row and
   routes through a `Switch` node, so FU1 and FU2 are guaranteed to be
   sent from the same Gmail that sent the first email.

3. **Daily limit**: a per-account cap (default `30 sends/day`) is enforced
   in the same Code node. Accounts at cap are excluded from the pool.
   This is a deliverability guardrail — Google will throttle/disable
   accounts that exceed organic sending patterns.

### Routing

```
Switch (mode = rules, on $json.assignedAccount)
 ├── gmail1 ──► Gmail Send 1   (creds: Gmail Account 1)
 ├── gmail2 ──► Gmail Send 2   (creds: Gmail Account 2)
 ├── gmail3 ──► Gmail Send 3   (creds: Gmail Account 3)
 ├── gmail4 ──► Gmail Send 4   (creds: Gmail Account 4)
 └── gmail5 ──► Gmail Send 5   (creds: Gmail Account 5)
                    │
                    ▼
                 Merge (append) ──► Update Sheet
```

One Gmail node per credential is the only clean way in n8n — credentials
cannot be selected via expression on Gmail nodes.

---

## 4. Workflow 1 — Main Sender (`01-main-sender.json`)

This is one workflow that handles **all three send stages** (first email,
follow-up 1, follow-up 2) on every run. It is cron-driven, so the same
schedule pushes new outreach AND fires due follow-ups.

### Trigger

`Schedule Trigger` — every 1 hour. A `Code` node gates execution to
business hours (09:00–17:00, Mon–Fri, configurable timezone).
Out-of-hours runs short-circuit immediately.

### Pipeline

```
Schedule Trigger (every hour)
   │
Business Hours Gate (Code)         ← exits if outside window
   │
Read Sheet (Google Sheets)         ← all rows
   │
Dedupe + Validate (Code)           ← marks duplicates, validates email regex
   │
IF (any duplicate flips needed) ──► Update Duplicates (Sheet) ─┐
   │                                                           │
Build Queues (Code)  ◄─────────────────────────────────────────┘
   │   produces 3 logical groups in one stream:
   │     • stage = "first"   (Email Status blank, not duplicate, not bounced)
   │     • stage = "fu1"     (sent ≥ 2 days ago, no FU1, no reply, no bounce)
   │     • stage = "fu2"     (FU1 ≥ 3 days ago, no FU2, no reply, no bounce)
   │
Account Allocator (Code)
   │   • applies daily cap per account
   │   • assigns gmail account for stage="first"
   │   • passes through assignedAccount for FU stages
   │   • drops items that overflow the cap (re-tried next run)
   │
Randomize Order (Code)             ← shuffle so accounts and stages interleave
   │
SplitInBatches (size 1)            ← strict sequential sending
   │
Prepare Email Content (Code)       ← template per stage, sets subject/body/threadId
   │
Switch by Account                  ← 5 outputs
   ├─► Gmail Send 1 ─┐
   ├─► Gmail Send 2 ─┤
   ├─► Gmail Send 3 ─┼─► Merge ─► Update Sheet ─► Human Delay (Code) ─► Wait ─┐
   ├─► Gmail Send 4 ─┤                                                        │
   └─► Gmail Send 5 ─┘                                                        │
                                                                              │
                              loop back to SplitInBatches  ◄──────────────────┘
```

### Stage selection logic (in `Build Queues` Code node)

```js
const now = Date.now();
const TWO_DAYS = 2 * 24 * 60 * 60 * 1000;
const THREE_DAYS = 3 * 24 * 60 * 60 * 1000;

function isStop(row) {
  return row['Reply Status']     === 'Replied'
      || row['Bounce Status']    === 'Bounced'
      || row['Duplicate Status'] === 'Duplicate'
      || row['Email Status']     === 'Failed';
}

function age(iso)      { return iso ? now - new Date(iso).getTime() : Infinity; }

if (isStop(row))                                                  → drop
else if (!row['Email Status'])                                    → stage = "first"
else if (row['Email Status']==='Sent'
        && !row['Follow Up 1 Status']
        && age(row['First Email Sent Date']) >= TWO_DAYS)         → stage = "fu1"
else if (row['Follow Up 1 Status']==='Sent'
        && !row['Follow Up 2 Status']
        && age(row['Follow Up 1 Date']) >= THREE_DAYS)            → stage = "fu2"
else                                                              → drop
```

### Dedup logic

- Lower-case + trim every email.
- First occurrence of each email → `Duplicate Status = Unique`.
- Subsequent occurrences         → `Duplicate Status = Duplicate`.
- `IF` node only updates rows whose duplicate status actually changed,
  to avoid hammering Sheets API.
- The queue builder always drops `Duplicate` rows.

### Human-like delay

After each send, a `Code` node picks a delay from a randomized
seed pattern with ±25% jitter:

```js
const seed = [3000, 3400, 4500, 5000, 7000, 8000, 9000, 11000, 13000];
const base = seed[Math.floor(Math.random() * seed.length)];
const jitter = 0.75 + Math.random() * 0.5;     // 0.75 – 1.25
const ms = Math.round(base * jitter);
return [{ json: { ...$json, delayMs: ms } }];
```

The `Wait` node consumes `={{ $json.delayMs }}` ms and feeds back into
`SplitInBatches`. Net effect: each email lands 2.25 s – 16.25 s after
the previous one, with no fixed cadence.

### Threading (deliverability win)

- After every Gmail Send, the response includes `threadId`.
- A Code node writes `tid:<threadId> | <existingNotes>` into `Notes`.
- For FU1 / FU2, `Prepare Email Content` reads the `tid:` prefix from
  Notes and passes it into the Gmail Send node’s `options.threadId`.
- Result: follow-ups appear in the same thread → much higher reply rate
  and far less likely to be marked as spam.

---

## 5. Workflow 2 — Reply Detector (`02-reply-detector.json`)

### Trigger

Five `Gmail Trigger` nodes — one per credential — each polling the
inbox every minute, filtering `INBOX -CATEGORY:promotions
-from:mailer-daemon@*`. They all funnel into a single `Merge` node.

### Pipeline

```
Gmail Trigger × 5 (one per account, INBOX, 1-min poll)
        │
      Merge (append)
        │
Extract Sender (Code)              ← parses From header → bare email
        │
IF is mailer-daemon? ──► drop (handled by bounce workflow)
        │
Read Sheet (Google Sheets)
        │
Match Lead (Code)                  ← case-insensitive email lookup
        │
IF lead found
        │
Update Sheet (appendOrUpdate)      ← Reply Status = Replied,
                                     Last Activity = now,
                                     Email Status = Sent (no overwrite if Failed)
```

### Why polling + 5 triggers

- Gmail Trigger uses the Gmail API `users.messages.list` under the hood.
- Each credential needs its own trigger node — there is no shared inbox.
- 1-minute polling is the practical floor on Gmail OAuth quotas; tighter
  polling burns quota with no real-world benefit.

### Sequence stop

The Main Sender already filters out `Reply Status === 'Replied'` in
`Build Queues`, so once this flag is set the lead automatically falls
out of all future runs. No separate "cancel" step needed.

---

## 6. Workflow 3 — Bounce Detector (`03-bounce-detector.json`)

### Trigger

Same five `Gmail Trigger` nodes, but filtered to bounce notifications:

```
from:mailer-daemon@googlemail.com OR
from:mailer-daemon@google.com OR
subject:"Delivery Status Notification (Failure)" OR
subject:"Address not found" OR
subject:"Mail Delivery Subsystem"
```

### Pipeline

```
Gmail Trigger × 5 (filtered to mailer-daemon)
        │
      Merge (append)
        │
Parse Bounce (Code)                ← extracts:
        │                            • original recipient address
        │                            • bounce class (hard / soft)
        │                            • diagnostic snippet
        │
IF parsed OK
        │
Read Sheet
        │
Match Lead (Code)                  ← case-insensitive email lookup
        │
Update Sheet (appendOrUpdate)
        │   Bounce Status   = Bounced
        │   Email Status    = Failed
        │   Last Activity   = now
        │   Notes           ← appends "BOUNCE: <diagnostic>"
```

### Bounce parsing heuristics (`Parse Bounce` Code node)

The body of a Gmail DSN contains stable markers we can grep:

```
Final-Recipient: rfc822; <email>
Status: 5.x.x         ← 5.x.x = hard bounce, 4.x.x = soft / transient
Diagnostic-Code: smtp; ...
```

Plus textual fallbacks for:
- `Address not found`
- `couldn't be delivered`
- `mailbox unavailable`
- `user unknown`
- `does not exist`

Soft bounces (`4.x.x`, "temporary failure") are **not** marked as
permanent — they are logged in Notes only, and the lead remains in the
sequence. Hard bounces (`5.x.x`, "permanent failure") flip
`Bounce Status = Bounced` and `Email Status = Failed`, which removes
the lead from all future Main Sender runs.

---

## 7. Deliverability protections (built in)

| Protection | Implementation |
|---|---|
| Daily per-account cap         | `Account Allocator` Code node, default 30/day  |
| Randomized order              | `Randomize Order` Code node (Fisher–Yates)     |
| Randomized human-like delay   | `Human Delay` Code + `Wait` node               |
| Business hours only           | `Business Hours Gate` Code node                |
| One email at a time           | `SplitInBatches` size = 1                      |
| Email regex validation        | `Dedupe + Validate` Code node                  |
| Skip duplicates               | `Duplicate Status = Duplicate` excluded        |
| Skip already-sent             | Stage selector drops anything with status set  |
| Skip bounced / replied        | Stage selector drops these                     |
| Threaded follow-ups           | `threadId` stored in `Notes`, reused on FU     |
| Don’t overwrite `Failed`      | Sheet update is conditional in reply workflow  |
| `appendAttribution = false`   | All Gmail Send nodes (no n8n footer)           |
| Retry on transient errors     | Each Gmail Send: `retryOnFail = true`, 3 tries |
| Continue on item error        | `continueOnFail = true` on Gmail Send + Sheet  |

---

## 8. Error handling

- Every external-call node (`Gmail Send`, `Google Sheets`) has
  `retryOnFail = true` (3 tries, exponential 1 s / 2 s / 4 s) and
  `continueOnFail = true` so a single bad row never aborts a batch run.
- A failed Gmail Send writes `Email Status = Failed` and
  `Notes = "SEND_ERROR: <message>"` so it is auditable in the sheet.
- A workflow-level `Error Trigger` (optional) can be wired to forward
  failures to Slack or email — see SETUP.md.

---

## 9. Scaling recommendations

1. **More accounts**: duplicate one of the 5 Gmail Send nodes, add a
   new credential `Gmail Account 6`, add a new branch on the `Switch`,
   and add the new gmail address to the `accounts` array in the
   `Account Allocator` Code node. Same in the Reply / Bounce workflows.
2. **Higher volume per account**: warm up 2–4 weeks (5 → 10 → 20 → 30/day)
   before raising the cap. Edit `DAILY_CAP` at the top of `Account
   Allocator`.
3. **Multiple campaigns**: duplicate the sheet, point a new copy of
   `01-main-sender.json` at it, and tag the workflow name. Keep one
   shared reply/bounce workflow per Gmail set.
4. **Switch storage to Postgres**: replace Google Sheets nodes with
   `Postgres` nodes — same shape, far higher throughput. Recommended
   beyond ~5k active leads.
5. **Domain-level safety**: only send from Google Workspace domains
   with SPF + DKIM + DMARC published. Free `@gmail.com` accounts are
   fine for testing; production should be `@yourdomain.com`.
6. **Inbox health checks**: weekly run a placement test (Mail-tester,
   GlockApps, etc.) for each sending account.

---

## 10. File map

```
.
├── README.md                        ← top-level overview + import steps
├── docs/
│   ├── ARCHITECTURE.md              ← this file
│   ├── SETUP.md                     ← step-by-step deployment
│   └── SHEET_TEMPLATE.md            ← sheet structure + sample data
├── templates/
│   └── email-templates.md           ← first / FU1 / FU2 copy
└── workflows/
    ├── 01-main-sender.json          ← importable n8n workflow
    ├── 02-reply-detector.json       ← importable n8n workflow
    └── 03-bounce-detector.json      ← importable n8n workflow
```
