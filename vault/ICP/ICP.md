---
updated: YYYY-MM-DD
owner: you@yourcompany.com
---
# ICP: target companies

The hub. This note holds the rules **every** ICP card shares. Each card in `Cards/` holds one segment: who the buyer is, its extra filters, priority, buyer roles, triggers, its own signals and where to find them, and its pilot design.

| Card | Segment | Status |
|---|---|---|
| [[ICP card 1]] | <segment name> | **active** |
| [[ICP card 2]] | <segment name> | paused |
| [[ICP card 3]] | <segment name> | paused |

To add a card: copy a card, give it the next number, add a row here. Signal IDs stay unique across cards (card 1: S10–S19, card 2: S20–S29, card 3: S30–S39 …).

## Current focus
<Month–Month YYYY>. **Lead research and the signal watch read this section first and stay inside it.**

- **Active cards:** [[ICP card 1]]. A paused card's signals are not scanned and its segments are not researched. Other cards only when you name them for a run. To switch a card on, add it to this line.
- **Regions and numbers per run:** <Region A> <5> per segment · <Region B> <5> per segment. <Which region comes first.>
- **Partners only, never leads:** <firms that sell something adjacent and could refer you; e.g. agencies or consultancies whose clients are your buyers>.
- **Judge a segment only after 30–40 of its accounts have been contacted.** Review this section at the end of each month.

## The one-sentence version
*Who, how big, what they do every week that makes your product matter, and why now.*

**<An organization with at least <size floor> in revenue or budget that <does the job your product improves> every week, where <what makes it hard or costly>, and that has a reason to act now.>**

---

## Hard filters: all must pass
1. **Size: at least <5M>** in revenue (or budget). No published number: estimate from staff (roughly <100–150k> per employee) and mark it *est.*
2. **Card filters:** a card can add its own.
3. **In scope** (a card's "Who") and not excluded below.
4. **Not already in HubSpot.**

## Not our customer
*Hard stops. Lead research drops these; the pitch skill writes a report with no email.*
- <…>
- Competitors and their investors ([[Competitors]]); firms in a public partnership with one are flagged, not pitched.
- Any use that breaks your acceptable-use policy: <link>.

---

## Company score (100)
Lead research and the pitch skill both score with this table. **Score strictly:** full marks only with a dated, sourced fact; an estimate or inference gets at most half. Most real candidates land between 45 and 70.

| Criterion | Max | Full marks when … |
|---|---|---|
| **Stakes**: how often they do the job, and what a mistake costs | 25 | <the job happens weekly and a mistake is expensive> |
| **Buyer**: a reachable person who can start a pilot | 20 | <the owning role is public and close to the budget> |
| **Complexity**: why the job is hard for them | 15 | <many audiences / sites / stakeholders / variants> |
| **Trigger**: a reason to act now | 20 | trigger in the last 90 days or a dated upcoming event |
| **Openness** | 10 | <already pays for something adjacent, or talks publicly about the problem> |
| **Reach and market** | 10 | in a focus region, warm path or findable contact |

Tiers: **A** 75–100 · **B** 55–74 · **C** 40–54 · below 40 dropped.

## Timing triggers
Shared by every card; each card adds its own.
- New head of <the function that owns the problem> in the last 6 months.
- <A public failure the product would have prevented.>
- Hiring for <roles that signal the problem>.
- Merger, spin-off, new practice or new office.

## Signals
Dated public events that `gtm-signal-watch` logs every week in `SIGNALS/`. They score the Trigger and Openness criteria. **A signal is a reason to write now, not proof of buying intent.** Where to look: each card's "Where to look" section and [[Signal sources]].

Shared signals (every active card):

| # | Signal | Counts toward | Points | Valid for |
|---|---|---|---|---|
| S1 | Hiring for <roles tied to the problem> | Trigger + Openness | 12 + 6 | 90 days |
| S2 | New leader, team or practice for <the function that owns the problem> | Trigger | 15 | 90 days |
| S3 | Named as a client in a new case study by a provider in a card's "Who already sells this job" (found by lead research) | Trigger + Openness | 8 + 10 | 90 days |

- Each criterion takes the **highest valid signal** at the firm; points never add up beyond its maximum.
- Validity counts from the signal's own date (award, registration, publication, posting), not from the day it was found.
- **Hot:** two or more signals at a firm within 30 days. Hot firms come first within their tier.
- **In emails:** refer to a signal as the public source shows it ("saw the announcement"), never as inside knowledge.

### Not a trigger
*Things that look like signals but have led nowhere for you. Add them as you learn; the skills score them 0.*
- <…>

---

## Budget lines
Which line a buyer would spend from, and what they call it.

| Buyer | Budget line or term | Notes |
|---|---|---|
| <…> | <…> | <…> |

---

## Question bank
The skills build **every** email question from these ("The question" in [[Outreach Rules]]). Write them as open interview questions about the buyer's work; the skills turn one into a one-line question for each email. Add a second language under each if you sell in two.

### Understanding their work
1. What kinds of <decisions in your area> take up most of your team's time?
2. Tell me about an important <piece of work> you did recently. What were you trying to achieve?
3. Who needed to <use / approve / react to> it?
4. Which parts were most difficult?

### Understanding their <customers / audiences / stakeholders>
5. How do you currently find out <what matters to them>?
6. Tell me about a time <the same thing worked for one group and failed for another>. What happened?
7. Which <groups> are hardest for you to understand, and why?

### Testing and decisions
8. How do you decide whether <the work> is ready?
9. When did your team last disagree about <it>? How did you resolve it?
10. What research or feedback do you use before an important decision?
11. Tell me about a time you wanted more evidence but couldn't get it. What got in the way?
12. How do deadlines affect how much evidence you can gather?

### Consequences and priorities
13. Tell me about a time <the work> didn't land as expected. What went wrong?
14. What happens internally when <it> goes wrong?
15. How much time or money do you spend on <the job> today?
16. If you could make one part of this easier, what would it be? Why?
17. What have you already tried, and how well did it work?
