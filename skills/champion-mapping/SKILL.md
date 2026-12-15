---
name: champion-mapping
description: Find the right champion at a target account - research the org, produce a dated stakeholder map coloured by buying role, and score a shortlist of champion candidates. Step 2 of the GTM Engine; with no company named it maps every company in the vault's LEADS lists that has no map yet, and saves maps to Champion Research.
---

# Champion mapping: find the right champion and map the account

Use this skill when the user wants to map a company's buying committee, power map or org chart for a deal, or find out who the likely champion, economic buyer and gatekeepers are at an account. It works mostly from public sources, before or early in engagement.

Output: (1) a dated **stakeholder snapshot map** in the legend below, (2) a **scored champion shortlist** (primary + backups), (3) **gaps to fill**. Developing and testing the champion afterwards is the job of the `champion-building` skill; end by handing over to it.

---

## 1. Core concepts

### 1.1 What a champion is (MEDDPICC)
All three traits at once; missing one = not a champion.
1. **Power and influence**: credibility; can get the economic buyer (EB) into a room and move a decision.
2. **Vested interest**: owns an outcome your solution improves (KPI, mandate, promotion, project).
3. **Sells internally for you**: advocates, forwards, convenes and defends your case when you are absent.

| Tier | What they do |
|---|---|
| Contact | Helpful, misses 2+ traits |
| Coach | Insight and introductions, but lacks power or a personal stake |
| Champion | All three traits, proven by actions |

A coach with power can be developed into a champion; a coach without power stays a coach.

### 1.2 Mobilizer lens (The Challenger Customer)
| Group | Profile | Tells |
|---|---|---|
| **Mobilizer** | Go-Getter | Action-oriented, builds the business case and pushes |
| Mobilizer | Teacher | Respected, shapes how peers frame problems |
| Mobilizer | Skeptic | Demands proof; their endorsement carries weight |
| Talker | Friend | Pleasant, agrees, advocates for nothing |
| Talker | Guide | Shares inside info; intelligence, not momentum |
| Talker | Climber | Advocates only while it helps their career |
| — | Blocker | Structural reason to oppose (incumbent vendor, competing project) |

Responsiveness is not influence. Skeptic objections are evidentiary; Blocker objections are structural. Ideal champion = Mobilizer + all three MEDDPICC traits.

---

## 2. Workflow

### Step 0 — Intake
Needed: target company (and unit/region if large), what is being sold (product, pilot, scope), the problem and which function feels it, deal stage, known contacts. Ask only for what is missing; if the user is away, state assumptions at the top and proceed.

If a CRM connector is available (e.g. HubSpot, Salesforce), read existing contacts, titles, notes and engagement history first. Real interactions outrank public signals.

**In the GTM Engine: which companies.** With no company named, take **every company in the `LEADS/` lists** (`Target companies — …`, not `LEADS/DONE/`) that has no champion map yet in `Champion Research/`, best score first. There is no ticking step: a company the user doesn't want is simply deleted from the list. A company named in the input is mapped whether or not it is on a list. More than 15 open companies: map the 15 with the highest score and say how many are left for the next run.

**Context.** Read the vault first (folder name in `GTM Settings.md`; directly if the folder is reachable, else through the Google Drive connector): `ICP/ICP.md` and the company's ICP card (its **buyer roles** are the starting hypothesis for Step 1), `Product/Product overview.md` (what is sold), the company's line in the lead list (score, trigger, sources), any `Accounts/<Company>/` folder, and earlier maps in `Champion Research/`. For a batch, map each company (one background agent per company if you can launch them, then check and finish each map yourself), and pick **2–3 entry points per account** for `gtm-pitch` (the primary candidate plus one or two backups at different branches).

### Step 1 — Buying hypothesis (before searching for people)
In 3–6 lines decide which branches matter:
- **Champion zone**: who feels the pain daily and owns the metric it hurts?
- **Economic buyer zone**: who can approve budget or kill the pilot?
- **Gatekeepers**: finance, legal/privacy, IT security, procurement.
- **Users / influencers**: who shapes requirements or uses the output?
- **Governance**: ownership, board, steering committees (relevant only if strategic or data-sharing).

Map only relevant branches, about two levels under the EB.

### Step 2 — Research (public, professional sources only)
Search per role, not one combined query.
- Company website, annual report, investor deck, governance/board pages.
- Press releases and news on appointments, departures, reorgs ("<company> appoints", "joins <company> as").
- LinkedIn profiles via web search (`site:linkedin.com/in "<company>" "<title>"`): current title and start date. Do not log in or scrape.
- Job postings: reporting lines, unfilled roles, tools, stated pains.
- Talks, podcasts, interviews, posts: priorities and vested-interest signals.
- Vendor case studies and partner announcements.
- Company registries (Companies House, Firmenbuch, Handelsregister) for directors and company secretary.

Rules:
- **Never invent a name.** A role that very likely exists with no holder found becomes an UNKNOWN node noting since when (e.g. "holder not found since Oct 2024").
- **Verify currency**: prefer sources from the last 12 months; flag older ones.
- **Source URL and date verified for every person.**
- **Solid line only when published**; otherwise dotted (inferred).
- **Privacy**: professional information only; no personal phones, private emails, home locations, family or private social accounts.

### Step 3 — Classify and score
Give every node exactly one map role. Score each plausible champion candidate 0/1/2:

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| Power & influence | No path to decisions | Respected in own team | Moves cross-functional decisions |
| Vested interest | No stake | Indirect benefit | Owns the KPI/mandate the problem hurts |
| Internal selling (evidence) | None | Supportive words | Has driven change before |
| Pain proximity | Far | Occasional | Daily |
| Access to EB | None | Indirect | Direct report or trusted adviser |
| Mobilizer profile | Blocker/Talker | Unclear | Go-Getter, Teacher or Skeptic |

Label each score `public signal` or `observed behaviour`; pre-contact scores are hypotheses.

Positive signals: owns a metric the problem damages; recently hired or promoted with a mandate (first 6–18 months); speaks publicly about the problem; led a similar initiative or bought a similar solution before; runs cross-functional projects; sits close to the EB.

Negative signals: owns the incumbent solution or vendor (possible Blocker); too junior with no EB path (Coach); recent or likely move; information sharer with no record of driving change (Guide).

Pick **one primary and one or two backup** candidates with a one-line reason each, and mark them mint. The EB is rarely the champion.

### Step 4 — Build the snapshot map
Legend (use exactly):

| Style | Meaning |
|---|---|
| Teal, solid | **Economic buyer / decision maker**: can approve budget or kill the pilot |
| Mint | **Champion candidate**: feels the problem every day and would sponsor the pilot internally |
| Yellow | **Influencer / user**: shapes the requirements or the business case, or would use the output |
| Red | **Gatekeeper / possible blocker**: finance, legal, IT security or procurement sign-off |
| Grey | Ownership or governance context. Only matters if the deal becomes strategic or a data-sharing partnership |
| Dashed white | **UNKNOWN**: the role very likely exists, but no holder was found publicly |
| Solid arrow / dotted arrow | Reporting line that is published / reporting line inferred |

Layout: governance on top, CEO/EB in the middle, functions below, UNKNOWN nodes as dashed leaves under their function. Label = `Name<br/>Title` plus a short qualifier when it explains power. About 30 nodes max. Title: `<Company> · stakeholder snapshot · <DD Mon YYYY>`.

```mermaid
flowchart TD
  OWN["Ownership Group<br/>Owner A 50% · Owner B 50%"]:::gov
  BOARD["Board<br/>Name · Name · Name"]:::gov
  CEO["Jane Doe<br/>CEO"]:::eb
  CFO["Name<br/>Chief Financial Officer"]:::gate
  GC["Name<br/>General Counsel"]:::gate
  PRIV["UNKNOWN<br/>Data Protection Lead"]:::unknown
  COO["Name<br/>COO"]:::eb
  OPS["Name<br/>Head of Operations Excellence"]:::champ
  ANA["Name<br/>Analytics Lead"]:::infl
  IT["Name<br/>IT Director"]:::gate
  SEC["UNKNOWN<br/>Head of Information Security"]:::unknown
  PROC["Name<br/>Head of Purchasing"]:::gate

  OWN --> BOARD --> CEO
  CEO --> CFO
  CEO -.-> GC
  GC -.-> PRIV
  CEO --> COO
  COO -.-> OPS
  OPS -.-> ANA
  COO -.-> IT
  IT --> SEC
  CFO -.-> PROC

  classDef eb fill:#00A19A,stroke:#00706B,color:#ffffff,stroke-width:2px;
  classDef champ fill:#C8F0E6,stroke:#13A89E,color:#111111,stroke-width:2px;
  classDef infl fill:#FFF3C4,stroke:#D9B84A,color:#111111;
  classDef gate fill:#F8D0D2,stroke:#C9485B,color:#111111;
  classDef gov fill:#E6E6E6,stroke:#9A9A9A,color:#111111;
  classDef unknown fill:#FFFFFF,stroke:#AAAAAA,color:#777777,stroke-dasharray:5 5;
```

Quote every label. Always render the map as a picture: when artifacts are available, publish a small HTML page that loads Mermaid from cdnjs and shows the map with the legend and tables below; otherwise draw it inline or deliver a .md with the Mermaid block plus an exported image.

### Step 5 — Refresh
In an active deal, refresh every ~30 days and at stage changes; re-verify job changes and replace UNKNOWNs as they are filled.

---

### Step 6 — Save
In the GTM Engine, save the output as `Champion Research/<Company> — champion map — <D Mon YYYY>.md` (the map's Mermaid block, legend, tables and sources), with the rendered picture (HTML or PNG) in a folder of the same name. Never overwrite an earlier map; a refresh is a new dated note. For a batch, also write `Champion Research/Champion maps — <D Mon YYYY>.md`: one line per account with the 2–3 entry points, their titles and why, ready to hand to `gtm-pitch`. When every company on a lead list has a map, move that list into `LEADS/DONE/` (if the vault only allows creating files, say so instead).

## 3. Output structure
1. **Header**: company · scope · snapshot date · confidence · assumptions.
2. **Stakeholder map** (rendered) + legend.
3. **Champion shortlist**: primary + backups, scorecard with evidence type, one-line rationale, Mobilizer-profile hypothesis.
4. **Who's who table**: name, title, map role, profile hypothesis, key evidence, source link, date verified.
5. **Gaps and unknowns**: each UNKNOWN role, why it matters, how to fill it.
6. **Hand-off**: the suggested first outreach angle for the primary candidate (their metric + one insight), and the next step: `gtm-pitch` on the entry points (before contact) or `champion-building` (in a live deal).
7. **Sources**.

## 4. Quality checks
- Every named person has a source and a verification date; nothing invented.
- Solid vs dotted lines honestly reflect published vs inferred.
- Finance, legal/privacy, IT security and procurement each have a node (named or UNKNOWN).
- Candidates are justified by vested interest and power, not friendliness.
- Pre-contact scores are labelled as hypotheses; no private personal data.

## 5. References
- MEDDICC — Champion: https://meddicc.com/what-is-meddpicc/champion
- Challenger — Mobilizers, Talkers and Blockers: https://challengerinc.com/the-challenger-customer-profiles/
- The Challenger Customer summary: https://pulserevops.com/sales-book-summaries/bs0025
- ZoomInfo — Stakeholder mapping: https://pipeline.zoominfo.com/sales/stakeholder-mapping