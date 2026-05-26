# Setup Guide

End-to-end deployment of the cold email system. Plan ~30–45 minutes the
first time (most of which is OAuth consent screens for the 5 Gmail
accounts).

---

## 1. Prerequisites

- **n8n**, version 1.50.0 or later (self-hosted or n8n Cloud).
- **A Google account** with access to Google Sheets.
- **Five Gmail accounts** for sending (ideally `@yourdomain.com`
  Google Workspace, not free `@gmail.com`, for production).
- Each sending domain must have **SPF**, **DKIM**, and **DMARC** records
  published. Without these, deliverability will be poor regardless of
  how good the workflow is.

---

## 2. Create the Google Sheet

1. Create a new Google Sheet, name it `Cold Email Leads`.
2. Rename the first tab to `Leads`.
3. In row 1, paste these column headers, in this exact order:

```
Company Name | Email | Assigned Account | Email Status | First Email Sent Date | Follow Up 1 Status | Follow Up 1 Date | Follow Up 2 Status | Follow Up 2 Date | Reply Status | Bounce Status | Duplicate Status | Last Activity | Notes
```

4. Optional: import sample rows from `docs/SHEET_TEMPLATE.md`.
5. Copy the sheet ID from the URL — the long string between `/d/` and
   `/edit`. You will paste it into all three workflows.

---

## 3. Configure n8n credentials

You need **two types** of credentials in n8n.

### 3.1 Google Sheets OAuth2

1. n8n → Credentials → New → `Google Sheets OAuth2 API`.
2. Follow the n8n docs to create OAuth client in Google Cloud Console.
3. Enable scope `https://www.googleapis.com/auth/spreadsheets`.
4. Name the credential exactly: **`Google Sheets — Cold Email`**.

### 3.2 Five Gmail OAuth2 credentials

For each of the 5 sending accounts, create a `Gmail OAuth2 API`
credential. **The names must match exactly** so the imported workflows
auto-bind:

| Credential name in n8n | Gmail address (your real address)  |
|------------------------|------------------------------------|
| `Gmail Account 1`      | gmail1@gmail.com                   |
| `Gmail Account 2`      | gmail2@gmail.com                   |
| `Gmail Account 3`      | gmail3@gmail.com                   |
| `Gmail Account 4`      | gmail4@gmail.com                   |
| `Gmail Account 5`      | gmail5@gmail.com                   |

Required Gmail OAuth scopes:

```
https://www.googleapis.com/auth/gmail.send
https://www.googleapis.com/auth/gmail.readonly
https://www.googleapis.com/auth/gmail.modify
```

For Workspace tenants, an admin must allow the OAuth client app, or
use a service account with domain-wide delegation.

---

## 4. Import the three workflows

In n8n: **Workflows → Import from file** for each:

1. `workflows/01-main-sender.json`
2. `workflows/02-reply-detector.json`
3. `workflows/03-bounce-detector.json`

After import, every Google Sheets and Gmail node will already point to
credentials by name. If anything shows red, re-bind it.

---

## 5. Configure the workflows

In **each** of the three workflows, open the node `Config` (a `Set`
node at the very top of the workflow) and update:

| Field            | Example value                              |
|------------------|--------------------------------------------|
| `sheetId`        | `1AbCdEfGhIjKlMnOpQrStUvWxYz0123456789` |
| `sheetName`      | `Leads`                                    |
| `timezone`       | `America/Los_Angeles`                      |
| `dailyCap`       | `30`                                       |
| `businessStart`  | `9`                                        |
| `businessEnd`    | `17`                                       |
| `account1Email`  | `gmail1@gmail.com`                         |
| `account2Email`  | `gmail2@gmail.com`                         |
| `account3Email`  | `gmail3@gmail.com`                         |
| `account4Email`  | `gmail4@gmail.com`                         |
| `account5Email`  | `gmail5@gmail.com`                         |
| `senderName`     | `Arush from Acme`                          |
| `replyTo`        | `arush@acme.com`                           |

Email copy lives in the `Prepare Email Content` Code node of
`01-main-sender.json`. Edit the `firstEmail`, `followUp1`, and
`followUp2` template literals — they support
`{{Company}}` and `{{FirstName}}` style placeholders that the node
fills from the sheet.

---

## 6. Activate

1. Activate **`02 — Reply Detector`** first.
2. Activate **`03 — Bounce Detector`** second.
3. Activate **`01 — Main Sender`** last.

The reason: you want the watchers running before any sends start, so
the very first reply or bounce is captured.

---

## 7. Test run

1. Add 2–3 rows to your sheet — one with a valid email you control,
   one with a deliberately bad address (e.g.
   `does-not-exist-asdf@gmail.com`) to test the bounce path.
2. In **Main Sender**, click **Execute Workflow** once manually.
3. Watch:
   - The valid lead → `Email Status = Sent`, `Assigned Account` filled.
   - The bad lead   → minutes later, `Bounce Status = Bounced`,
     `Email Status = Failed`.
   - Reply to the email you received → `Reply Status = Replied`.
4. Wait 2 days, run again → FU1 sends from the same account.
5. Wait 3 more days, run again → FU2 sends.

Or to test faster, temporarily lower the constants in
`Build Queues` (`TWO_DAYS`, `THREE_DAYS`) to `60_000` ms each.

---

## 8. Production checklist

- [ ] All 5 sending domains have SPF, DKIM, DMARC.
- [ ] All 5 Gmail accounts warmed up to ≥ 30 sends/day organically.
- [ ] `appendAttribution = false` confirmed on all Gmail Send nodes
      (it is in the imported JSON; just double-check).
- [ ] Daily cap set realistically (`30` is safe; `50` is aggressive).
- [ ] Business hours match your buyer’s timezone, not yours.
- [ ] Email copy has been spam-checked (Mail-tester ≥ 8/10).
- [ ] One-line plain-text unsubscribe in the email body
      (`Reply STOP and I'll remove you.` or a Mailto link).
- [ ] Owner reviews the sheet daily for the first week.

---

## 9. Adding a 6th Gmail account

1. Create a new credential `Gmail Account 6`.
2. In `01-main-sender.json` — `Account Allocator` Code node,
   add `'gmail6@gmail.com'` to the `accounts` array.
3. Add a new rule branch to the `Switch by Account` node
   (value = `gmail6@gmail.com`) → new `Gmail Send 6` node bound to
   credential `Gmail Account 6` → wire to `Merge`.
4. Repeat the new credential + new Gmail Trigger in
   `02-reply-detector.json` and `03-bounce-detector.json`.

---

## 10. Optional: workflow-level error alerts

Create a 4th tiny workflow:

```
Error Trigger ──► Slack / Discord / Gmail Send (to ops@yourdomain.com)
```

Then in each main workflow’s **Settings → Error Workflow**, point at
that error workflow. Any uncaught failure surfaces in your ops channel.
