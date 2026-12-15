# Quiet Engine

**A founder-led go-to-market engine that runs on Claude, quietly.** It works every morning while you sleep, and nothing leaves your outbox without your click.

Skills do the research and the writing, scheduled tasks run them, an Obsidian vault holds everything it knows, and every email lands in your Gmail Drafts. You read the drafts and click Send.

It was built over a few months of real B2B outbound to senior buyers (hundreds of pitches, champion maps, follow-up sequences) and then stripped of everything company-specific. What's left is an empty shell: **you fill in the vault with your product and your ICP, and the engine works for you.**

![Quiet Engine: Claude and the Obsidian vault power lead research, email drafts, follow-ups and meetings. The first draft starts the sequence on Day 0. Meeting insights return to the vault for future outreach.](assets/quiet-engine-overview-898323a0.png)

---

## Install

Open **Claude Code** in this folder and say:

```
Install Quiet Engine (follow INSTALL.md)
```

Claude Code then, with you:
1. asks where the vault should live (best: a Google Drive folder synced to your computer) and copies `vault/` there;
2. installs the skills into `~/.claude/skills/` and packages them as ZIPs to upload to the Claude app, where connectors and scheduled tasks run;
3. tells you which connectors to connect (Gmail, HubSpot, Google Drive, Apollo, Granola);
4. hands over to **`gtm-setup`**, which reads your website, decks and past meetings, interviews you in a few short rounds, fills `GTM Settings`, the `Product/` notes, the ICP hub and the first ICP cards, creates the HubSpot pipeline on your yes and leaves a `Setup checklist.md` of what's still empty;
5. lists the scheduled tasks to create, with times in your time zone.

Prefer filling the vault by hand? Follow `vault/Start here.md`. Every note has `<…>` placeholders and *italic hints*. The notes that matter most for good emails: **`Product/Product overview.md`**, **`Product/Arguments.md`**, **`Product/Useful Links.md`**, **`ICP/ICP.md`** (especially the question bank), one **ICP card**, and **`Best Practices/Outreach Rules.md`**.

**First run:** `gtm-lead-research` for card 1 (ask for 3 companies) → `champion-mapping` → `gtm-pitch` on one person → open Gmail Drafts → send.

---

## What it does

1. **Finds companies** in the segments you choose (ICP cards): from public registers, trade press and your known accounts' websites (weekly **signal watch**), and on demand (**lead research**), which also reads the published client lists of whoever already sells the job you do: their clients already have a budget for it. Never one that's already in your CRM.
2. **Maps every account** on the lead lists and picks 2–3 people to write to (**champion mapping**). No ticking: delete a line from a list if you want to skip a company.
3. **Researches each person and writes one email for them** (**pitch**): a one-page report with a relevance score, the one argument that fits their problem, one question about their work, their work email from Apollo, call and LinkedIn notes. **The email is created as a Gmail draft.** On your yes, a deal is created in HubSpot.
4. **You click Send.** From then on the **daily follow-up run** works out what's due across email, calls and LinkedIn, and **drafts every follow-up in its Gmail thread**: follow-up 1, follow-up 2, the break-up. Calls and LinkedIn messages come in the morning report.
5. **After a reply or a meeting**, it pulls your Granola notes into the account's folder, adds new buyer questions to your Product QA, drafts the recap email and helps you develop the champion until there's a meeting on the calendar.

## Why it works
- **One argument, one question, written for one person.** Every email starts from something the reader *did*, names a problem in their own work, says what they'd get, and asks one question they can answer from memory. No templates, no mail-merge, no meeting ask in a cold email.
- **The skills hold the procedure; the vault holds the knowledge.** Change a rule in a note and the next run follows it. Nothing about your company is written into a skill.
- **Nothing is sent without you.** Every email is a draft. Credits and CRM writes follow the permissions you set.
- **Focus.** Only active ICP cards are researched; a segment is judged after 30–40 accounts, not after five.
- **Every fact is sourced**, every lead list and signal is dated, nothing is overwritten. The vault becomes your sales memory.

---

## What's in the repo

```
quiet-engine/
├── README.md
├── INSTALL.md               the installer: a prompt for Claude Code
├── CLAUDE.md                tells Claude Code how to install and edit this repo
├── assets/                  the graphic (PNG + its HTML source)
├── skills/                  one folder per skill, each with a SKILL.md
│   ├── gtm-setup/             interviews you and fills the vault
│   ├── gtm-signal-watch/      step 0  · weekly signals
│   ├── gtm-lead-research/     step 1  · target companies
│   ├── champion-mapping/      step 2  · stakeholder map + entry points
│   ├── gtm-pitch/             step 3  · report, email, Gmail draft, touches
│   ├── gtm-followup/          step 5  · daily follow-ups as Gmail drafts
│   ├── gtm-meeting-debrief/   step 8  · Granola → account folder, recap draft
│   └── champion-building/     step 8  · champion tests, call prep, MAP
├── scheduled-tasks/         ready-to-paste prompts for every recurring run
└── vault/                   the empty Obsidian vault (copy this)
    ├── Start here.md
    ├── GTM Settings.md        ← fill first: you, mailbox, regions, CRM IDs, permissions
    ├── Pipeline.md            steps, folders, HubSpot stages
    ├── Product/               everything about what you sell
    │   ├── Product overview.md
    │   ├── Core Messaging.md
    │   ├── Arguments.md
    │   ├── Product QA.md
    │   ├── Useful Links.md
    │   ├── Competitors.md
    ├── ICP/
    │   ├── ICP.md             the hub: current focus, filters, score, signals, question bank
    │   └── Cards/             ICP card 1 (active) · 2 · 3 (paused)
    ├── Best Practices/        Outreach Rules · Sequence · Deal health · Outreach learnings
    ├── SIGNALS/  LEADS/  Champion Research/  Pitches/  Accounts/
```

---

## What you need

| Tool | What it's for | Used by | Required? |
|---|---|---|---|
| **Claude Code** | installs the engine (see INSTALL.md) | installer | yes |
| **Claude** (a paid plan with skills, connectors and scheduled tasks) | runs the skills and the scheduled tasks | all | yes |
| **Obsidian** | reading and editing the vault | you | recommended (it's just Markdown) |
| **Google Drive** (desktop sync) + the **Google Drive connector** | the vault lives in a synced Drive folder, so scheduled runs can read it while your computer is off | all scheduled tasks | yes, for scheduled runs |
| **Gmail connector** | creates the drafts, reads sent mail and replies | pitch, follow-up, debrief | yes |
| **HubSpot connector** (free CRM is enough) | exclusion list, deals, stages, activity | lead research, pitch, follow-up, signals | yes |
| **HubSpot Sales extension for Chrome** | logs and tracks the email when you hit Send in Gmail | you | recommended |
| **Apollo connector** | work emails (and phones) by credit | pitch | recommended (Hunter works as fallback) |
| **Granola connector** | meeting notes and transcripts | meeting debrief, champion building | optional |
| **Claude desktop app** with your vault folder connected | direct file access when you work interactively | all | recommended |

### How email drafting and tracking fit together
1. The skill writes the email into `Pitches/…/email.md` **and** creates a Gmail draft (plain text, your sign-off, in the right thread for follow-ups). It never sends.
2. You open Gmail → Drafts, read it, click **Send**.
3. Tracking, pick one:
   - **HubSpot Sales extension for Chrome** with "Log" and "Track" switched on by default: the email is logged on the contact and opens/clicks are tracked when you send it.
   - **HubSpot BCC logging address** in `GTM Settings.md`: the skills add it to every draft, so the sent email is logged on the contact even without the extension (no open tracking).
   - Neither: the daily follow-up run reads Gmail directly, so the sequence still works; HubSpot just won't show the emails.
4. Optional: set `CRM write mode: stages` in `GTM Settings.md` and the follow-up run moves each deal to the next stage once Gmail shows the email went out.

Turn drafts off (`Create Gmail drafts: off`) and everything is written as text in the chat and the vault instead.

---

## Your week

| When | Runs | You |
|---|---|---|
| Monday, early | Signal watch | Read the 4-line summary; signals at known accounts become hooks |
| When leads run low | `gtm-lead-research` | Skim the new list in `LEADS/`; delete lines you want to skip |
| Then | `champion-mapping` (every company on the lists) → `gtm-pitch` | Approve credits and HubSpot records; send the drafts in Gmail; send the LinkedIn requests |
| Weekdays, morning | Follow-up run | Send the drafts waiting in Gmail, make the calls, send the DMs and log them as HubSpot notes |
| After a meeting | `gtm-meeting-debrief`, `champion-building` | Send the recap draft; book the next step |
| End of month | — | Review Current focus in `ICP/ICP.md`; switch cards on or off; add learnings to `Outreach learnings.md` |

## What stays manual (on purpose)
- **Clicking Send.** Every email, every time.
- **Vetoing companies.** The lists are ranked and everything on them gets mapped; delete a line to skip a company.
- **Spending credits and writing to the CRM**, unless you allow it in `GTM Settings.md`.
- **Calls and LinkedIn.** The engine tells you who, when and what to say; you do it and log it (`LinkedIn message sent, <date>: …` as a HubSpot note, so the next run knows).
- **Closing out** a sequence and **changing the rules.** The skills suggest edits to the ICP or the rules; they change them only when you agree.

---

## Customising

| You want to… | Change |
|---|---|
| Target a new segment | Copy an ICP card in `ICP/Cards/`, fill it, add it to Current focus in `ICP/ICP.md` |
| Change what an email may say | `Best Practices/Outreach Rules.md` |
| Change the cadence | `Pipeline.md` → Cadence, and `Best Practices/Sequence — multichannel.md` |
| Go email-only | Remove the call and LinkedIn columns in `Sequence — multichannel.md` |
| Add a language | A "Writing in <language>" section in Outreach Rules, a region row in `GTM Settings.md`, translated question bank in `ICP.md` |
| Add an argument | `Product/Arguments.md` (next free number; never renumber) |
| Use another CRM | Replace the HubSpot steps in the skills (search for "HubSpot"); the vault side stays the same |
| Stop Gmail drafts | `GTM Settings.md` → Create Gmail drafts: off |

Skill history lives in Git: commit before you edit a skill. After editing, ask Claude Code to re-install it (INSTALL.md step 2).

## FAQ
**Does it ever send an email?** No. The skills create drafts and are told never to call a send tool; the scheduled-task prompts repeat it.

**What if my computer is off?** Scheduled runs read the vault through the Google Drive connector. That connector can create files but usually can't edit files it didn't create, so the skills write changes into new dated files (signals, run logs) and apply them in place on the next run that has direct access.

**Why does the first email have no link and no meeting ask?** Senior buyers rarely say yes to a meeting with a stranger, and links in cold emails hurt deliverability and replies. The first email earns a one-line answer; links and offers come in the follow-ups and after a reply.

**Why "don't name the product"?** Readers care what they'd get, not what it's called. It's a default in Outreach Rules; delete it if your name is your strongest asset.

**Can I use it without Obsidian?** Yes. The vault is plain Markdown, CSV and JSON. Obsidian just makes the links and tables pleasant to work with.

**How long until it works well?** The first pitch is only as good as `Product/` and the ICP card. Expect to tune `Outreach Rules.md` and `Arguments.md` after the first 20–30 emails; log what you learn in `Outreach learnings.md`.
