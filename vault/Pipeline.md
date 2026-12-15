---
updated: YYYY-MM-DD
owner: you@yourcompany.com
---
# Pipeline

How a target company becomes a pitch, a sequence and a meeting; which skill does each step and where it writes. **The skills read this note:** if a folder or stage changes, change it here.

| # | Step | Skill | Writes to |
|---|---|---|---|
| 0 | Weekly signal scan (scheduled) | `gtm-signal-watch` | `SIGNALS/Signals — <D Mon YYYY>.md` + `SIGNALS/signals-<YYYY-MM-DD>.csv` + `SIGNALS/snapshots/pages-<YYYY-MM-DD>.json` (new files every run, never edited) |
| 1 | Find target companies in the active ICP cards (signals, research, and the clients of whoever already sells the job) | `gtm-lead-research` | `LEADS/Target companies — <D Mon YYYY>.md` (a ranked list) |
| 2 | Find the champion at **every** company on the lead lists (delete a line to skip one) | `champion-mapping` | `Champion Research/<Company> — champion map — <D Mon YYYY>.md`; fully mapped lists move to `LEADS/DONE/` |
| 3 | Research and pitch the chosen people | `gtm-pitch` | `Pitches/<Region>/<firstname-lastname>/`: `report.md` + `email.md` + `touches.md`; **a Gmail draft of the first email**; on your yes a HubSpot deal at Prospecting |
| 4 | **You** click Send in Gmail and send the LinkedIn request | — | move the folder to `Pitches/<Region>/SENT/`; deal → Outreach Sent |
| 5 | Daily follow-ups, calls and LinkedIn steps (scheduled) | `gtm-followup` | **Gmail drafts in the thread** for every email due; calls and LinkedIn messages in the chat |
| 6 | Close out: no reply 4 business days after the break-up | — | deal → Closed – no reply |
| 7 | Recycle: 30 days after Closed – no reply | `gtm-pitch` | a new pitch (new moment) and a **new deal** `<Name> - <Company> (2)` |
| 8 | After a reply or a meeting | `gtm-meeting-debrief`, `champion-building` | `Accounts/<Company>/` (meeting notes, current state); new buyer questions into `Product/Product QA.md` |

## Folders
- `GTM Settings.md` — who you are, regions, mailbox, CRM IDs, what the skills may do on their own.
- `Product/` — everything about what you sell: overview, messaging, arguments, Q&A, links, demo script, competitors, proof points, wording per segment. The pitch and follow-up skills read it on every run.
- `ICP/` — [[ICP]] (the hub: Current focus, shared rules, score, shared signals, question bank) and `Cards/`, one note per ICP card. Only the cards named active in Current focus are used.
- `Best Practices/` — [[Outreach Rules]] (binding for every email), [[Sequence — multichannel]], [[Deal health and closing emails]], [[Outreach learnings]]. Every note here is read by the pitch and follow-up skills.
- `SIGNALS/` — weekly output of `gtm-signal-watch`, plus [[Signal sources]] (run limits, website checks) and [[watchlist]].
- `LEADS/` — target-company lists, plus HubSpot batch files (payloads, receipts) and the daily follow-up run notes (`LEADS/Follow-up runs/`). Finished lists move to `LEADS/DONE/`.
- `Champion Research/` — champion maps.
- `Pitches/<Region>/` — one folder per person; `SENT/` once sent. A second version of a pitch goes into `v2/`, `v3/` … inside the person's folder; earlier files are never overwritten.
- `Accounts/` — one folder per live account (a reply, a meeting, a pilot): meeting notes, analysis, call prep, current state.

## HubSpot: the Outreach pipeline
Create one deal pipeline in HubSpot (Settings → Objects → Deals → Pipelines) with these 9 stages, in this order (add pilot or on-hold stages later if you need them), then paste the IDs here (open a stage's menu, or ask Claude to read them with the HubSpot connector). The skills look stages up by the IDs in this table.

| Stage | ID |
|---|---|
| Prospecting (pitch written, not sent) | `<id>` |
| Outreach Sent | `<id>` |
| Follow Up 1 | `<id>` |
| Follow Up 2 | `<id>` |
| Break Up | `<id>` |
| Meeting Scheduled | `<id>` |
| Closed Won | `<id>` |
| Closed Lost | `<id>` |
| Closed – no reply (recycle after 30 days) | `<id>` |

Pipeline ID: in [[GTM Settings]].

## Cadence
Business days from the last email sent: Follow Up 1 after 5 · Follow Up 2 after 7 · Break-up after 7 · Close out 4 days after the break-up with no reply. Calls and LinkedIn: [[Sequence — multichannel]]. They are logged as activities and never change the stage.

Pause days for one region only (e.g. a national holiday week): list them here; for contacts in that region those days don't count for any due date.
- `<none>`

## HubSpot rules for new deals
- Pipeline: the Outreach pipeline, stage Prospecting.
- No close date.
- Associate every deal with its contact and its company.
- Deal name: `<Firstname Lastname> - <Company>`; a recycled contact's next attempt gets ` (2)`, ` (3)` … at the end.
- If the pitch found a work email, write it to the contact's Email field; LinkedIn URL to `hs_linkedin_url`.

## Recycling
- At close-out, move the deal to Closed – no reply. The date it entered that stage starts the 30 days.
- Ready to recycle = 30 days passed, and nobody said no, bounced or left the role. Closed Lost is never recycled.
- A recycled contact gets a new deal and a new pitch with a new moment (ideally a signal); never a hook or question from an earlier attempt.

## LinkedIn logging
The HubSpot connector can't read HubSpot's own LinkedIn activities, so log every LinkedIn message as a **note** on the contact and the deal:
- `LinkedIn message sent, <date>: <text>` — a message you sent
- `LinkedIn reply, <date>: <text>` — their answer
