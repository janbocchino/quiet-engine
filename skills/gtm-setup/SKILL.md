---
name: gtm-setup
description: Sets up the GTM Engine for a new company - interviews the founder, fills GTM Settings, the Product notes and the first ICP cards in the vault from their answers, website, decks and past meetings, checks the connectors, creates the HubSpot pipeline and the scheduled tasks on their yes. Use for "set up the GTM engine", "onboard", or "what's still missing in my GTM vault".
---

# GTM setup

Turns the empty vault from the repository into a working one. Run it once at the start, and again any time with "what's still missing?" to get the gap list (section 7 only).

The vault is an empty shell: every note has `<…>` placeholders and *italic hints*. This skill fills them **from evidence** (the user's answers, their website, their documents, their past meetings), never from guesses. What it can't fill, it lists.

## 0. Find the vault
The user copied the repository's `vault/` folder somewhere (often a Google Drive folder synced to their computer, opened in Obsidian). Look for a folder containing `GTM Settings.md` among the folders you can reach (a folder connected from the user's computer, e.g. via `device_bash`; a local path; or the Google Drive connector, searching for `GTM Settings.md`). Not found: ask where they put it, or ask for access to that folder once. Direct file access is much better than Drive for setup (the Drive connector can't edit files it didn't create); if only Drive works, write the filled notes as new files with ` (filled)` in the name and tell the user to replace the templates.

## 1. Gather what already exists (before asking anything)
Quietly collect material, so the interview only asks what can't be found:
- **Their website** (ask for the URL if `GTM Settings.md` doesn't have it): product pages, pricing, case studies, about, careers, blog. WebFetch.
- **Their documents**, if the user points at them or connectors reach them: pitch deck, one-pager, sales notes, FAQ (Google Drive, Notion, uploaded files).
- **Past customer meetings** (Granola, if connected): `search_meetings` for external meetings in the last 90 days; read the summaries; use transcripts for the buyers' exact questions and words. These are the best source for `Product QA.md`, `Arguments.md` and the ICP.
- **HubSpot** (read-only): companies with deals and won deals, industries, countries: who has bought so far.
- **Gmail** (read-only, optional, only with the user's OK): recent replies from prospects, for objections and wording.

## 2. Interview
Short rounds with the question tool (or plain questions), most important first, each question standalone. Skip what section 1 already answered; show what you found and ask only for corrections.

**Round 1 — basics:** company, product name, sender name and role, sending mailbox, home time zone, regions they sell into (countries, email language), whether the product is available everywhere or only in some regions.
**Round 2 — the product:** in one sentence what the buyer gets; what goes in and what comes out; the strongest proof they can name in writing; what it can't do yet; what they never want promised.
**Round 3 — the buyer:** their best 3–5 customers or warmest prospects and why those; who signed and who used it; what made them act now; who has *not* bought and why; size floor; who is "not our customer"; competitors.
**Round 4 — how they sell:** email only or also calls and LinkedIn; what they may offer after a reply in each region (demo, trial, run on their material, pilot); pilot shape and fee logic if any; words they love and words they hate.
**Round 5 — permissions:** Gmail drafts on or off; CRM write mode (`ask`, `read-only`, `stages`); Apollo credits (`ask`, `auto:<n>`, `off`).

## 3. Fill the vault
Write into the notes in place, keeping their headings (the skills find sections by heading). Delete a hint once its line is filled; leave `<…>` where nothing is known. Every claim about the product gets its source in the note (a page, a meeting, the user).
1. `GTM Settings.md`: every value from rounds 1 and 5.
2. `Product/Product overview.md` (incl. Proof points with "May appear in", and Offer and pilot), `Core Messaging.md` (Client track first, then wording per segment, explaining it without the tech, demo script), `Useful Links.md` (only real, working URLs; check each with WebFetch), `Product QA.md` (every real buyer question found in meetings, marked 🗣 with source; expected ones 🔮), `Arguments.md` (numbered, grouped A–F, each with source and limits; mark which may never be an email's argument), `Competitors.md`.
3. `ICP/ICP.md`: one-sentence version, hard filters, size floor, Not our customer, the score's "Full marks when …" column for their business, shared triggers and signals (S1–S3), budget lines, and the **question bank** rewritten for their buyer's work (keep the four groups).
4. `ICP/Cards/`: draft up to three cards from round 3 and the customer evidence, one per segment, with Who, buyer roles, the decision sold into, triggers, signals with IDs, **Where to look** (real registers, tender portals, trade press for that segment and region) and starting sources for lead research. Card 1 active, the rest paused. Show the cards and let the user choose which is active; update Current focus.
5. `Best Practices/Outreach Rules.md`: the region table from round 4, the words to avoid, a "Writing in <language>" section per email language. Keep the defaults the user didn't object to.
6. `Best Practices/Sequence — multichannel.md`: if email only, remove the call and LinkedIn columns and say so at the top.
7. Each card's **Who already sells this job**: ask who sells the job their product does today to that segment (agencies, consultants, incumbent tools, direct competitors); list 3–10 providers that publish their clients, with the client-page URL.

## 4. HubSpot pipeline
Check whether an outreach pipeline with the stages in `Pipeline.md` exists. If not, show the stage list and, **only on the user's yes**, create it with the HubSpot connector (pipeline and stages in that order). Then write the pipeline ID and every stage ID into `Pipeline.md` and `GTM Settings.md`, and the portal ID and deal link. If the connector can't create pipelines, give the user the click path (Settings → Objects → Deals → Pipelines) and read the IDs back once they've made it. Mention the optional HubSpot BCC logging address and the HubSpot Sales extension for Chrome (log and track sent emails) for `GTM Settings.md`.

## 5. Connectors check
List which connectors this session has and what each enables, in one short table: Gmail (drafts), HubSpot (CRM), Apollo (work emails), Google Drive (vault access for scheduled runs), Granola (meeting debriefs), Hunter (fallback for emails). For each missing one, say which skills lose what, and suggest connecting it (use the connector suggestion tools if available).

## 6. Skills and scheduled tasks
- Check which of the GTM skills are available (`gtm-pitch`, `gtm-followup`, `gtm-lead-research`, `gtm-signal-watch`, `champion-mapping`, `champion-building`, `gtm-meeting-debrief`). Missing ones: point to the repository's `INSTALL.md`.
- Offer to create the scheduled tasks from the repository's `scheduled-tasks/` folder (the prompts are there; the user can paste them or attach the folder): follow-up run (weekdays), signal watch (Mondays), with times in the user's time zone. Create each **only on the user's yes**, with a scheduling tool if this session has one; otherwise show the prompt and schedule to paste. Say which approval setting each task got.

## 7. Gap list and first run
End with:
- **Still empty:** every note with `<…>` left, in order of how much it blocks (Settings and Outreach Rules block every email; Useful Links blocks follow-ups; Where to look blocks the signal watch).
- **First run:** the order to try it in: `gtm-lead-research` for card 1 (ask for 3 companies) → `champion-mapping` → `gtm-pitch` on one person → check the Gmail draft → send it.
- Write the gap list into the vault as `Setup checklist.md` (overwrite only an earlier checklist from this skill).
