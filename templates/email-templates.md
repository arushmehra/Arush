# Email Templates

These are the default templates baked into the
`Prepare Email Content` Code node of `01-main-sender.json`.

To change copy, edit that node directly — no workflow re-import needed.

---

## Variables

The Code node injects these placeholders before sending:

| Placeholder       | Source                                |
|-------------------|---------------------------------------|
| `{{Company}}`     | `Company Name` column                 |
| `{{FirstName}}`   | first token of `Company Name`         |
| `{{SenderName}}`  | Config node `senderName`              |

---

## First email

```
Subject: Quick question about {{Company}}

Hi {{FirstName}} team,

I help companies like {{Company}} cut their outbound cost-per-meeting
by 40%+ without hiring SDRs. Took a look at what you’re doing — there
are a couple of things I think we could move the needle on.

Worth a 15-min look this week?

– {{SenderName}}

P.S. If you’d rather I stop reaching out, just reply STOP and I’ll
remove you from my list.
```

---

## Follow-up 1 (sent ~2 days later, in the same thread)

```
Subject: Re: Quick question about {{Company}}

Hi {{FirstName}} team,

Bumping this — I know inboxes are noisy.

If outbound is on your roadmap for the next quarter, a 15-min call is
probably worth it. Happy to share a 1-page teardown of your current
funnel either way.

– {{SenderName}}
```

---

## Follow-up 2 (sent ~3 days after FU1, same thread, last touch)

```
Subject: Re: Quick question about {{Company}}

Hi {{FirstName}} team,

Last note from me — I don’t want to clutter your inbox.

If now isn’t the right time, totally fair. Just reply with a number
1–3 and I’ll know how to handle this:

  1  Interested, send a calendar link
  2  Not now — circle back in Q3
  3  Not interested — remove me

– {{SenderName}}
```

---

## Copy guidance

- Keep each email under 90 words. Anything longer destroys reply rates
  on cold.
- One ask per email. Either a meeting **or** a reply, never both.
- No images, no tracking pixels, no link shorteners. They tank
  deliverability.
- Plain text only. The Gmail Send node is configured `emailType: text`.
- One light `P.S.` opt-out line in the first email satisfies CAN-SPAM
  intent and signals you’re not a spammer.
