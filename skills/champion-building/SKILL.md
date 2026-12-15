---
name: champion-building
description: Develop and test a champion during a live deal - debrief calls against champion tests, prep the next meeting, build enablement assets (one-pager, Three Whys, mutual action plan) and track champion health. Reads the GTM vault and, if connected, Granola meeting notes.
---

# Champion building: develop and test the champion

Use this skill once there is a named champion candidate in a live deal, for example: "I just talked to X, is she a champion?", "prep my next call with her", "draft the one-pager she can take to her CFO", "he went quiet, what now?", "review the champion on this deal". It works from observed behaviour (call notes, transcripts, emails, CRM activity), not public research. To find candidates and map the account first, use `champion-mapping`; its shortlist, scorecard and map are this skill's starting input when they exist.

---

## 1. Core concepts

**Champion (MEDDPICC)** = all three at once: **power and influence**, **vested interest** (owns an outcome you improve), **sells internally for you** when you are absent. Contact < Coach < Champion. A coach with power can be developed; a coach without power stays a source of intel while you find another candidate.

**Mobilizer lens (The Challenger Customer)**: Mobilizers = Go-Getter, Teacher, Skeptic. Talkers = Friend, Guide, Climber. Plus Blocker. Judge by what they do *between* meetings: Mobilizers forward, convene and re-explain your case in their own words; Talkers consume and wait. Responsiveness is not influence.

**Development principles**
- Trust comes from being consistent, reliable and honest, including bad news.
- Be friendly, not friends: keep the relationship outcome-driven so you can still make hard asks. Being too close to call them to task defeats the purpose.
- Tie everything to their personal win (KPI, mandate, promotion).
- They must be able to sell without you: the **Three Whys** — why change at all, why now, why you over alternatives (including doing nothing) — in their company's language.
- Arm them with *their* internal artifact, not your sales deck.
- A good champion widens your access; never let them be your only thread.

---

## 2. Inputs
Ask only for what is missing: the deal (company, what is sold, stage), the candidate (name, role), and the latest evidence (notes, transcript, email thread). If a `champion-mapping` output exists in the conversation or the user's files, use it. If a CRM connector is available, read the contact's activity and notes; never write to the CRM without asking.

**Meeting notes.** If the Granola connector is available and the user refers to a meeting ("my call with X yesterday"), find it with `search_meetings` (participant or company), read it with `get_meetings`, and use `get_meeting_transcript` when the notes miss a detail. What the buyer said, in their words, outranks any summary. Without Granola, use the notes or transcript the user pastes, or the meeting notes in the account's vault folder.

**The GTM vault** (folder name in `GTM Settings.md`; read it directly if the folder is reachable, else through the Google Drive connector) holds more:
- `Accounts/<Company>/`: earlier meeting notes, current state, call prep.
- `Pitches/…/<person>/report.md` and `email.md`: what was researched and said before.
- `Champion Research/`: the champion map.
- `Product/`: `Core Messaging.md` (client objections, value points, "Explaining it without the tech", "Demo script"), `Product QA.md` (ready answers), `Product overview.md` → "Offer and pilot" (pilot design, fee logic for the mutual action plan) and "Proof points" (what may be named).
- `ICP/Cards/`: the card's pilot design and buyer roles.
- `Best Practices/Deal health and closing emails.md`: the five deal checks and closing emails.
Use them as a starting point for the objection answers, the Three Whys and the pilot plan. They never replace the customer's own language and numbers.

**Saving.** Write call prep to `Accounts/<Company>/Call Prep — <D Mon YYYY>.md` and enablement assets to `Accounts/<Company>/`. Emails this skill writes (recaps, a mutual action plan, a note to their leader) become Gmail drafts when "Create Gmail drafts" in `GTM Settings.md` is on, replying in the existing thread; never send them.

---

## 3. Modes — pick the one that fits the request

### Mode A — Debrief an interaction
Score the latest interaction and update the champion's status.
1. Extract evidence for each trait (power, vested interest, internal selling) and the Mobilizer profile. Quote or closely cite the notes; label each item `observed` or `claimed`.
2. Update the **test tracker** (section 4) with anything passed, failed or attempted.
3. Classify: Contact / Coach / Champion-in-development / Champion, with the reason.
4. Flag red flags (section 5).
5. Recommend the **single next ask** (the next untested item in the tracker) and how to phrase it as joint planning.

### Mode B — Prep the next meeting
Produce a one-page prep:
- **Objective**: what must be true after the meeting.
- **The one ask**: the next test, with exact phrasing.
- **Insight to bring**: one point about their metric or mandate that reframes their thinking.
- **Questions** (5–7), mixed from:
  - "What does success on this look like for you personally in 12 months?" (vested interest)
  - "Who else needs to weigh in, and would you introduce me?" (internal selling)
  - "Can we get [EB] on a call in the next two weeks?" (access to power)
  - "Who internally is most skeptical, and why?" / "What are other vendors saying that lands with your team?" (political risk)
  - "How would you pitch this to your CFO?" (value articulation)
  - "Walk me through how a decision like this gets approved and signed." (decision and paper process)
- **Likely objections** and answers.
- **What to do if they hedge**.

### Mode C — Build enablement assets
Create what the champion needs to sell internally, written in their company's language and for their audience. Deliver as an editable document the user can share or adapt.

**Internal one-pager / 3-slide case (for the EB)**
1. The problem and what it costs today (their numbers, sourced).
2. Goal and success metrics.
3. Proposed pilot: scope, duration, resources, cost.
4. Expected outcome and how it will be measured.
5. Risks and how they are handled (security, legal, change).
6. Timeline and decision needed, by whom, by when.

**Three Whys sheet**: one paragraph each for why change, why now (compelling event, cost of waiting), why us (differentiation vs named alternatives and doing nothing).

**Objection pack by gatekeeper**: for finance (payback, budget line), IT security (data, access, certifications), legal/privacy (DPA, data residency, IP), procurement (vendor onboarding, pricing logic). Each: likely objection, short answer, proof point, who on your side can help.

**Mutual action plan**

| Step | Owner (their side / your side) | Date | Status | Notes |
|---|---|---|---|---|
| Problem and metrics agreed | | | | |
| EB meeting | | | | |
| Security / legal review | | | | |
| Business case approved | | | | |
| Procurement / contract | | | | |
| Pilot kickoff | | | | |

**EB meeting prep for the champion**: what the EB cares about, the 3 points to land, the ask, the likely pushback and answers.

### Mode D — Champion health review
For one deal or across several: show the test tracker, trait scores (0/1/2, labelled `observed` or `claimed`), Mobilizer profile, red flags, days since last meaningful action, number of other active threads. End with one verdict:
- **Keep developing** — with the next ask.
- **Multi-thread now** — champion is real but you are single-threaded.
- **Switch candidate** — they have stayed a Coach/Talker after repeated tests; name the backup.
- **Not qualified** — no champion and no credible candidate; say what that means for the forecast.

### Mode E — Champion went dark or left
- Went dark: don't assume either a stall or a scheduling issue; verify through a second contact, send a short value-based note (not "just checking in"), and review what the last ask was. If there is no second contact, say plainly that the deal was single-threaded.
- Left the company: reactivate the backup candidate immediately, ask the departing champion for a warm handover if appropriate, update the map, and treat their new company as a new opportunity.

---

## 4. Test tracker (escalating asks)
Run continuously; frame each ask as joint planning that protects their internal credibility.

| # | Test | Pass looks like | Status | Date | Evidence |
|---|---|---|---|---|---|
| 1 | Co-creates the mutual action plan | Engages and adds owners and dates | | | |
| 2 | Quantifies pain and metrics | Shares numbers or names who has them | | | |
| 3 | Names the EB and maps decision + paper process | Clear names, steps, timelines | | | |
| 4 | Introduces you to the EB | Meeting booked, ideally within ~2 weeks | | | |
| 5 | Shares political risk | Names skeptics, objections, competitor intel | | | |
| 6 | Accepts help with the business justification | Works on the case with you | | | |
| 7 | Articulates your value alone | Explains why change/now/you in own words; defends differentiation | | | |

Status: not tried / passed / partial / failed. A frank "not yet, here's why, try this route" counts as partial or pass. Hedging, silence, or "let me take it to my team" followed by nothing is a fail.

---

## 5. Red flags
- Only good news; never names an objection or skeptic.
- You have met nobody else in the account.
- Can't or won't name the EB or the process.
- Refuses or ignores the mutual plan.
- Repeats your pitch instead of their own case.
- Disappears when the deal stalls.
- Advocacy tracks their career moves rather than the outcome (Climber).
- You feel too close to them to ask for something hard.

---

## 6. Quality checks
- Every judgement points to evidence; claimed vs observed is labelled.
- Each output ends with one concrete next ask, not a list of ten.
- Enablement assets use the customer's language and numbers, are short, and are written for the internal reader (EB, CFO, security), not as vendor marketing.
- No invented figures: missing numbers are marked as placeholders for the champion to fill.

## 7. References
- MEDDICC — Champion: https://meddicc.com/what-is-meddpicc/champion
- MEDDICC — Building champions virtually (Dick Dunkel): https://meddicc.com/resources/building-virtual-champions-in-meddic-sales
- SalesHood — 7 champion tests checklist: https://saleshood.com/blog/b2b-sales-checklist-champion/
- AmpUp — 4-test champion qualification framework: https://www.ampup.ai/resources/sales-champion-qualification-framework
- The Challenger Customer summary (Mobilizers, arming them): https://pulserevops.com/sales-book-summaries/bs0025