---
name: gtm-pitch
description: Turns a person's name (or the champions from a champion map) into a first-contact pitch in the GTM vault - a one-page report with a 0-100 relevance score, their work email from Apollo, a short individual email saved as a Gmail draft, and touches.md for calls and LinkedIn. Step 3 of the GTM Engine.
---

# GTM pitch

Input: one or more names (optionally organization, role, country), or "the champions in <champion map note>".
Output: in the vault, `Pitches/<Region>/<firstname-lastname>/report.md` (one page, for the user), `email.md` (the first email) and `touches.md` (calls and LinkedIn); **a Gmail draft of the email**, ready to send; on the user's yes, a HubSpot deal at Prospecting.

The skill is three things: **understand the product, understand the customer, sell.** The email is where they meet: the sender noticed something the person did, it touches a real problem in their work, the product would show them something useful about exactly that, and the email asks one easy question. Every email is written for this one person.

**Never send an email.** The draft waits in Gmail; the user reads it and clicks Send.

## 1. Load the context (silently)
Everything this skill knows about the company, the product, the rules and the targets lives in one Obsidian vault. Read it on every run; the vault changes, this skill doesn't.

**Finding the vault.** Its folder name is in `GTM Settings.md` (default `GTM Vault`). Access, in this order:
1. **Direct file access**, if the vault folder is reachable from your tools (a folder connected from the user's computer, e.g. via `device_bash` under `$HOME/mnt/<folder name>`, or a local path). If it isn't connected, ask for access once.
2. **Google Drive connector** (load its tools with ToolSearch if deferred): find notes by title under the vault folder (or the folder ID in `GTM Settings.md`), read with `read_file_content` or `download_file_content`, write new files with `create_file` (title with extension, `disableConversionToGoogleType: true`).
3. Neither works: say so, write the files locally, send them, and say they still need to go into the vault.

Find notes by name, not path; skip `.obsidian/` and `.trash/`.

Read:
- **`GTM Settings.md`**: sender, sign-off, regions and their pitch folders, mailbox, CRM IDs, CRM write mode, whether to create Gmail drafts, Apollo rules.
- **`Best Practices/`, every note.** `Outreach Rules.md` is binding: what the product is in an email, the offer by region, the pilot rule, what never goes into an email, form, the question, writing in other languages. Refer to its sections by their headings. The other notes are evidence and newer learnings; apply them.
- **`ICP/ICP.md`** (the hub): the company score, Not our customer, shared triggers and signals, and the **question bank** at the end (the source of every email's question). **The organization's ICP card** (`ICP/Cards/`, the card whose "Who" fits): its buyer roles, triggers, signals and the decision it sells into.
- **`Product/`**: `Product overview.md` (above all "The base idea, for emails" and "Status by region"), `Core Messaging.md` (Client track only; "Words we avoid"), `Arguments.md` (every buyer argument, with sources and limits, and which never go into an email), `Core Messaging.md` → "Wording per segment" (the prospect's words), `Useful Links.md` (for the report's "after a reply" line; first emails have no links), `Product overview.md` → "Proof points" (what may be named where), `Competitors.md`.
- **`Pipeline.md`**: folders, file names, HubSpot stage IDs.
- **Signals:** rows for the organization's root domain in `SIGNALS/signals-*.csv` whose `valid_until` is today or later. A published case study or client listing at a provider (an S3 row, or the lead list's 'Why now') is a possible moment or an openness fact; cite it as the public source shows it, never as knowledge of their spend. Search by domain with a script; never load whole CSV files or the signal notes.

Precedence when notes disagree: `Outreach Rules.md` → `ICP.md` → `Useful Links.md` → the Product notes → older notes.

## 2. Understand the customer
**Identify.** Current title, organization, country and a public professional profile. Several people with the name: prefer the one who fits the ICP; still unclear, ask (unattended: pick the likeliest and say so in the report). Professional life only.

**What's already known.** Before searching the web:
- An existing folder for this person anywhere in `Pitches/` (incl. `SENT/` and `v<n>/`): this becomes a new version; read the earlier report and email so you don't repeat them. A recycled contact: read every earlier email in Gmail too; the new pitch needs a new moment, ideally a valid signal, and never repeats a hook or question from an earlier attempt.
- The organization's champion map in `Champion Research/` and its folder in `Accounts/`.
- HubSpot (read-only): the contact, open deals, colleagues at the same organization; plus other people folders in `Pitches/` at the same organization.

**The company.** What the organization does, for whom, size, where it operates. Its own website plus one independent source.

**The person** (roughly 8–15 searches and fetches, last 12 months, weighted to the last 90 days):
- **Their moment:** something they did or said: an event, talk, podcast, launch, decision, new role. Date, source and details. Collect two or three candidates; prefer something done live.
- **Their company's signal** (from the rows above): the way in when the person has a visible part in it; otherwise context for the problem.
- **Their words:** how they talk about their topic, so the email sounds like a reply to them.
- **Their problem:** what makes their work hard, in their words. Check it against every argument in `Arguments.md` and note each one with real evidence at this person (one line each, with source).

Keep a source list (title, publisher, date, URL). Paraphrase; quotes under 15 words.

**Relevance score 0–100.** Apply the company score in `ICP.md` to this person in this organization. A soft signal, not a gate: only a disqualifier stops the run ("Not our customer", a competitor or its investor, a private individual, not in the role or not identifiable). Then write the report with the reason and no email.

## 2a. Choose the argument
Each first email makes the **one** argument from `Arguments.md` that fits this person best. No rotation: fit decides.
1. Leave out the arguments `Arguments.md` keeps out of emails.
2. Of the rest, take the one with the strongest, most specific evidence at this person, ideally tied to their moment or signal. If none has evidence, take the most general problem argument and say why in the report.
3. Colleagues at one organization get different arguments.
4. The argument decides "The problem", "What they would see" and which question-bank question the ask is built on.

## 3. Email address (Apollo)
Skip for a disqualified prospect. Load the `apollo_*` tools with ToolSearch if deferred. Free first: `apollo_contacts_search`, then `apollo_mixed_people_api_search` (name plus org domain or LinkedIn URL). Only when one record clearly matches employer and title, enrich with `apollo_people_match` (costs a credit), work email only, following "Work-email lookups" in `GTM Settings.md` and the tool's confirmation rules. For several names, ask about credits once for all. Unattended without an `auto` allowance: spend nothing, note the Apollo ID and "enrichment pending". Discard an address at another organization. Note the LinkedIn URL from the search results (free). Phone numbers only as "Phone numbers" in `GTM Settings.md` allows; otherwise write "phone pending" in `touches.md`.

No Apollo connector: try Hunter if connected (same credit rules), else leave the address empty and say so.

## 4. The report
```markdown
# <Name> — <Title>, <Organization> · <Country>
Contact: <email> (<source>, <status>, <date>) | not found | enrichment pending
**Relevance <xx>/100** · <one line why> · Researched <date>

## The company
<3–4 sentences: what they do, for whom, size, where, main customers or audiences> [n]

## Who they are
<3–4 lines: role and since when, background that matters, what they work on> [n]

## The moment
<the way in: what they did or said, when, details> [n] · Backup moments: <1–2> [n]
Company signal: <[S<n>] summary, date · way in | context> | none

## The argument
#<n> <name> · fits because: <one line> [n] · runner-up: <#n and why it fits less, or none>

## The problem
<the problem this argument addresses, in their words> [n]

## What they would see
<plain words, for this case> · Decision maker / budget: <name or "unknown"> [n]

## The question and what follows
Question in the email: <…> (built on question bank: <which>) · After a reply: <the offer for their region per Outreach Rules, plus the link from Useful Links that fits> · Next question: <…>
Colleagues in outreach: <names and status, or "none found"> · Champion map: <note or "none">

**Score:** Stakes <x>/25 · Buyer <x>/20 · Complexity <x>/15 · Trigger <x>/20 · Openness <x>/10 · Reach <x>/10 = <xx>. Risks: <…>
<for v2+: **What changed vs v<n>:** <one line>>

## Sources
[1] <Title> — <Publisher>, <date> — <URL>

CRM contact: <HubSpot link or "not in HubSpot"> · Gmail draft: <link or "not created: reason">
```
Mark inferences *(inference)*. Write the report in the user's working language. The report may state product status, region and offers openly; the email never does.

## 5. The email
Write `email.md` in the person's working language. The reader should take away:
- **The sender noticed something they did**, specific to its occasion.
- **A problem in their own work** inside that moment, close to their words: the one the chosen argument addresses.
- **What the product would show about exactly that problem**, in plain words, written fresh ("What the product is, in an email" in Outreach Rules). Follow its rule on naming the product.
- **One easy question about their work**, answerable from memory in one line, built from the question-bank question that fits the problem ("The question" in Outreach Rules).

These are takeaways, not slots: one sentence can carry two, the question can come first. Length, links, asks and what never goes in: `Outreach Rules.md`. Sign off exactly as in `GTM Settings.md`.

**Written individually.** Start from the person's material, not from an earlier email or a pattern. To choose the form (way in, shape, where the product comes in, kind of question, register, length band, subject), make the choices deliberately different from the last few emails you wrote; if a skill for random or varied choices is available (e.g. `string-seed-of-thought`), use it. Then let the person's material decide. For a colleague of someone already contacted, use a different moment and question.

**Before saving:** someone who has never heard of the company understands after one read what they would get and what is asked; the way in is something they did; every fact is real and sourced; the question fits their problem and wouldn't fit any other prospect; the email makes the chosen argument and no other; nothing from "Never in an email"; inside the word range.

Format of `email.md`:
```
To: <email, if found>
Subject: <…>

<email, including the sign-off>

---
**Internal notes – do not send**
- Argument: #<n> (<name>)
- Moment and its source · the question-bank question the ask is built on · sources for every fact · word count · form choices
- Colleagues in outreach · anything to verify before sending
- Gmail draft: <draft ID> | not created: <reason>
```

## 5a. touches.md
Every pitch with an email also gets `touches.md`: the material for the LinkedIn request, DMs and two calls around the emails (`Sequence — multichannel.md`). If that note says email only, skip this file. Everything in Outreach Rules applies. The lines are ideas in the person's language, never a script.

```
# <Name> — touches
LinkedIn: <URL> | not found · Phone: <number> (<source>) | phone pending | not found · Region: <Region>

## Call opener (Day 2 and Day 8)
<2–3 lines: who the sender is, the email's moment and its question asked out loud. No product paragraph.>

## If nobody answers
<voicemail idea, about 15–20 seconds, pointing to the email> · <message for an assistant: the topic and when the sender will call again>

## LinkedIn DM ideas (only once connected)
Day 2: <two lines picking up the email's topic, no link>
Day 12: <two lines on the Follow Up 2 topic, and that it's fine if the sender has the wrong person>
```

## 6. The Gmail draft
When "Create Gmail drafts" in `GTM Settings.md` is `on`, an address was found and the prospect isn't disqualified:
1. Load the Gmail tools with ToolSearch if deferred. Check the connected account is the sending mailbox in `GTM Settings.md`; if not, create no draft and say so.
2. Look for an existing draft to the same address (`list_drafts` or a search for `in:drafts to:<email>`). If one exists for this pitch, update it with `update_draft` instead of creating a second.
3. Create it with `create_draft`: `to` = the address, `subject`, `body` = the email text above the `---` line exactly as saved (plain text, sign-off included), signature as "Gmail signature on drafts" in `GTM Settings.md`. If a "HubSpot BCC logging address" is set, put it in `bcc`.
4. Write the draft ID into `email.md`'s internal notes and the report's last line.

Never call `send_message` or any send tool. No address yet ("enrichment pending"): no draft; say that the draft follows once the address is found (re-run the skill for that person, it updates the folder and creates the draft).

## 7. Save and deliver
- **Folder:** the region's pitch folder from `GTM Settings.md` → `Pitches/<Region>/<firstname-lastname>/`. Slug in lowercase ASCII (ä→ae, ß→ss). If the person already has a folder (also under `SENT/`), write into a new `v<n>/` inside it. Never overwrite.
- **Several names:** with more than three, research each person with one background agent if you can launch them (sections 2–3, research only, returns notes and sources), then write all reports and emails yourself so the emails differ from each other. Also write `new-pitches-<YYYY-MM-DD>-ranked.md` in the region folder: rank, score, contact · organization, argument, links to report and email, work address, draft status.
- **Chat:** for one person, send `report.md`, `email.md` and `touches.md` in one go if you can send files; for a batch, the ranked note. Reply in 2–3 lines: score, the argument, the way in and the question, the address and its status, **"Draft is waiting in Gmail"** (or why not), anything to verify. Say where the files are in the vault.
- **HubSpot** as "CRM write mode" in `GTM Settings.md` allows (default: only on the user's yes in this conversation): create the missing contacts and a deal `<Name> - <Organization>` per person in the Outreach pipeline, stage Prospecting (IDs from `Pipeline.md`), associated with the contact and the company; write the work email, LinkedIn URL and any phone number to the contact; for a recycled contact, a new deal with ` (2)`, ` (3)` … at the end of its name. Save the payload and receipt in `LEADS/`. Otherwise create or change nothing in HubSpot or Apollo.
- **After sending** (the user's step): move the folder to `Pitches/<Region>/SENT/`, the deal to Outreach Sent, and send the blank LinkedIn request the same day.
- **After a reply:** if the user shares a reply or call notes later, use `gtm-meeting-debrief` or `champion-building` with the report and the sent email.
