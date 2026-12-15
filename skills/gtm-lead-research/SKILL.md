---
name: gtm-lead-research
description: Finds new target companies in the active ICP cards that pass the vault's ICP filters and are not yet in HubSpot, and returns them as a ranked list in the vault's LEADS folder. Step 1 of the GTM Engine. Companies only - no people, no emails.
---

# GTM lead research: a list of target companies

This skill finds **companies and organizations** and returns **a ranked list of them**, nothing else. No people, buyer roles or emails: those come later (`champion-mapping`, then `gtm-pitch`). A company already in HubSpot or already known in the vault is never a new lead.

Input (all optional): number per region, one region only, cards or segments to include or skip, a focus ("only companies with a project announced this quarter"). Without input, the active ICP cards, regions and numbers come from **Current focus** in `ICP/ICP.md`.
Output: one list note in the vault's `LEADS/` folder, plus a short reply.

## 1. Load the context (silently)
Everything this skill knows about the ICP and the pipeline lives in one Obsidian vault. Read it on every run; it changes, this skill doesn't.

**Finding the vault.** Its folder name is in `GTM Settings.md` (default `GTM Vault`). Access, in this order: (1) direct file access, if the vault folder is reachable from your tools (a folder connected from the user's computer, e.g. via `device_bash`, or a local path; if it isn't connected, ask for access once); (2) the Google Drive connector (find by title under the vault folder; read with `read_file_content` / `download_file_content`; write with `create_file`, `disableConversionToGoogleType: true`). Neither works: say so and stop; this skill writes nowhere else. Find notes by name; skip `.obsidian/` and `.trash/`.

Read:
- **`ICP/ICP.md`** (the hub): the only source for hard filters, the size floor, Not our customer, the company score, tiers, shared triggers and signals. Its **Current focus** names the active cards, regions, numbers per run and who counts as a partner only. No `ICP.md`, or no active card → stop and say so.
- **Each active card** in `ICP/Cards/`, in full: Who, card filters, priority, buyer roles, triggers, signals, **starting sources for lead research** and **Who already sells this job**.
- **`Product/Competitors.md`**: companies to exclude.
- **`GTM Settings.md`**: regions and their countries.
- **Signals:** rows in `SIGNALS/signals-*.csv` with `section` = `new` and `valid_until` today or later (filter with a script; don't open the notes).
- **`Pipeline.md`**: folders and file names.
- **What is already known:** every company in earlier `LEADS/` lists (incl. `DONE/`), `Champion Research/`, the organizations in `Pitches/` (incl. `SENT/`), the folders in `Accounts/`.

## 2. Build the exclusion list (before research)
1. **HubSpot** (read-only; load the tools with ToolSearch if deferred). Pull all companies (name, domain, country; page with `offset`) into a local file. Note which have a deal in the Outreach pipeline, and tag each with its ICP card *(inference from name and domain)*: this shows how many accounts each focus card already has in outreach.
2. Add every known company from section 1.
3. Keep names plus root domains. Mark **parent organizations** (groups, networks, federations with chapters): their sub-units are known accounts, not new leads.

## 3. Research: one agent per focus card and region
**Focus, not breadth.** A segment can only be judged after 30–40 of its accounts have been contacted, so each run stays inside Current focus:
- **Cards:** the active ones. Others only when the user names them for this run.
- **Regions and numbers:** from Current focus; otherwise 10 per card per region.
- **Partners only** (as Current focus lists them) are never customer leads. Count them under "Left out".
- **"Not our customer" is a hard stop.**

**Signals first.** Firms from the signal rows that fit a focus card and are not on the exclusion list are candidates before any search.

**Then the clients of those who already sell the job.** Each active card lists providers under "Who already sells this job" (agencies, consultancies, incumbent tools, competitors). Their published clients already pay for the job, so they come next:
- Fetch each provider's client pages (the URL in the card; else find the clients, references, case-study or customer-story page from its navigation). On a case-study index, open the newest 10 cases for the client, the date and what was done. A page that refuses (robots.txt, 403, login) is noted and skipped, never routed around.
- A client is a candidate when it passes the hard filters and the card's Who, and isn't on the exclusion list. Country from evidence about the client, never from the provider's language or a global logo list.
- A case study dated within 90 days is signal **S3** (Signals in `ICP.md`) and scores Trigger and Openness; an undated logo or client list counts toward Openness only, never as the trigger.
- **Providers themselves are never leads.** Nor are competitors, or anyone `ICP.md` lists as partners only.
- Read at most 30 provider pages per run; say which providers were left.

If you can launch background agents, launch one per focus card and region, in parallel, and wait for all. Otherwise do the same work yourself, card by card.

Each agent's prompt contains:
- Card, region, the user's focus if given, today's date, and that triggers must be looked up, not taken from memory.
- The full `ICP.md` text, the full card text, and the exclusion list (with parent organizations).
- Its signal candidates (the CSV rows) and provider-client candidates (with the case or list as evidence), scored with the Signals rules and tagged `[S<n>]`.
- The card's starting sources for the region; about 15–20 searches, primary sources first.
- Task: up to **the target number + 4 candidates** that pass every hard filter and card filter, scored with the company score and ordered by score. **Score strictly:** full marks only with a dated, sourced fact; an estimate or inference gets at most half. Most real candidates land between 45 and 70. Web search only: no Apollo, Hunter or HubSpot calls, no writing anywhere.
- Return per candidate: company, root domain, country, card, score with sub-scores, revenue or budget with source (*est.* if estimated), the trigger with date and source, card-filter evidence, confidence, source URLs. Plus the companies rejected and why.

## 4. Merge, check and rank
1. Pool the candidates per region; remove duplicates (keep the better-sourced entry).
2. **Check against HubSpot again:** root domain and distinctive name token, with spelling variants and parent group; `search_crm_objects` for doubtful matches. Same domain or same organization = out.
3. **Sub-units of known organizations are not new leads.** List them under "Expansion within known accounts" (exception: a country unit of a group that buys separately; flag "group in HubSpot: <record>").
4. Re-check scores for consistency across agents and lower inflated ones. If more than half the list scores 75 or higher, recalibrate before ranking.
5. Keep the **top N per region by score**, nothing below the lowest tier. Never pad one region with another or with sub-units; a short list is the honest result ("n of 10").

Don't create or change anything in HubSpot or Apollo.

## 5. The list
File: `LEADS/Target companies — <D Mon YYYY>.md`. If the name exists, add ` (2)`; never overwrite. Every fact has a source; mark inferences *(inference)*.

```markdown
---
date: <YYYY-MM-DD>
hubspot_companies_checked: <n>
---
# Target companies — <D Mon YYYY>
Focus: <cards> · <Region A> <n> of <target> · <Region B> <n> of <target> · Filters and score: [[ICP]]
In outreach so far: <card> <n> accounts · <card> <n> accounts (aim: 30–40 per card before judging it)
Next: champion-mapping maps every company on this list. Delete a line to skip a company.

## <Region A>
- **<Company>** · <domain> · <country> · <card> · **<score>** · <size> · Why now: <[S<n>]> <trigger, date> [n]

## <Region B>
- …

## Runners-up
<next 3–5 per region, one line each with score>

## Expansion within known accounts
- <Sub-unit> (parent: <HubSpot record or note>): <trigger, date>. Via the existing contact.

## Left out
<counts: in HubSpot n · known in vault n · below size floor n · competitor n · partner n · other n; name only notable ones>

## Sources
[1] <Company>: <title> — <URL>
```
Sort by score. One line per company.

## 6. Reply
3–5 lines: focus cards, how many per region (n of target), how many came from signals and how many from provider client pages, the top two per region with their trigger, how many accounts each card now has in outreach (of 30–40), how many were removed as known, anything to verify. Next step: `champion-mapping` (it takes every company on the list; the user deletes a line to skip one), then `gtm-pitch` on the 2–3 entry points it picks per account. If a run shows the ICP should change (e.g. a card keeps failing the size floor), suggest the edit to `ICP.md`; change it only when the user agrees.
