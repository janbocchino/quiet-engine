---
name: gtm-signal-watch
description: Weekly scan for dated public signals (contracts won, projects announced, hires, new leaders or practices, deadlines, case studies, reports) at the firms in the active ICP cards, logged in the vault's SIGNALS folder for lead research, pitches and follow-ups. Step 0 of the GTM Engine; usually a Monday scheduled task.
---

# GTM signal watch

This skill finds **dated public events** that give a firm a reason to hear from you now, and logs them. It writes no emails, picks no people and changes nothing in HubSpot, Apollo or Gmail.

It holds the procedure only. What counts as a signal, its points and rules are in the **Signals** section of `ICP/ICP.md` (rules and shared signals) and of each **active ICP card** (its own signals). Where to look is in each active card's **Where to look** section; run limits and website checks are in **`SIGNALS/Signal sources.md`**. Active cards are the ones named under Current focus in `ICP.md`; a paused card is not scanned.

Output: three **new** files per run in `SIGNALS/`. Earlier files are never edited; together they are the log.
- `signals-<YYYY-MM-DD>.csv`: every signal, one row each. **This is what the other skills read.**
- `Signals — <D Mon YYYY>.md`: a short note for the user, only what they can act on.
- `snapshots/pages-<YYYY-MM-DD>.json`: what the website checks saw, for next week's comparison.

## 1. Load the context (silently)
**Finding the vault.** Its folder name is in `GTM Settings.md` (default `GTM Vault`). Read and write, in this order:
1. **Direct file access**, if the vault folder is reachable (a folder connected from the user's computer, e.g. via `device_bash`, or a local path).
2. **Google Drive connector** (scheduled runs while the computer is off): load the tools with ToolSearch if deferred; find notes by title under the vault folder; read with `read_file_content` or `download_file_content`. Write with `create_file` into `SIGNALS` (or its `snapshots` subfolder): file name with extension as `title`, `contentMimeType` `text/csv`, `text/markdown` or `application/json`, `disableConversionToGoogleType: true`.

Neither works → say so and stop.

Read: `ICP/ICP.md` (Current focus, Signals, hard filters, Not our customer, partners only), every active card in `ICP/Cards/` (Who, Signals, Where to look), `SIGNALS/Signal sources.md` and `SIGNALS/watchlist.md`, `Product/Competitors.md`, `GTM Settings.md` (regions), `Pipeline.md` (its folder names win), and the newest snapshot. No Signals section, no active card or no `Signal sources.md` → stop and say so.

## 2. Firms
- **Known accounts:** firms with a champion map in `Champion Research/`, folders in `Accounts/`, and companies with a deal in the Outreach pipeline (HubSpot, read only: name, domain, deal stage). Plus the watchlist's Add list, minus its Remove list.
- **New firms:** everything else the register and tender scans find. Lead research does the full HubSpot check later.

## 3. Scan
**Registers, tenders, trade press:** for each active card, the sources in its **Where to look** section, for the regions in Current focus, inside the window `Signal sources.md` sets. Use WebSearch and WebFetch; facts and dates come from the source, never from memory. A source that refuses or can't be read is noted and skipped; never route around it.

**Website checks** for known accounts, up to the limit in `Signal sources.md`. Reuse page URLs from the newest snapshot; find new ones when they fail. Keep per page only a list of items (title, URL, date shown). An item not in the newest snapshot is a candidate. A firm without a snapshot yet: only items dated inside the window count; the rest is next week's baseline.

Classify with the shared Signals table in `ICP.md` and the tables of the active cards; drop what `Signal sources.md` lists as not signals and what `ICP.md` lists under "Not a trigger". The provider-client signal (S3) is not scanned here: `gtm-lead-research` finds it when it reads the providers' client pages.

## 4. Check
- Each signal needs a source URL and its own date; no source → drop. Undated website items get "first seen <today>".
- Skip what earlier CSV files already hold (same domain and signal with the same source URL). Search them by domain; don't load them whole.
- Points, validity and Hot exactly as the Signals section says.
- `section` per row: `known`, `new` (passes the hard filters as far as can be seen; size *est.* or unknown), `outside_focus` (fits only a paused card), `partner` or `competitor`.

## 5. Write
**CSV** (UTF-8, header row), one row per signal:
`signal_date,date_found,firm,domain,country,segment,signal,client,topic,summary,source_url,trigger_points,openness_points,valid_until,hot,section,deal_stage,confidence,icp_card`
- `signal` as its ID (`S1`, `S10` …); `icp_card` = the number of the card the firm fits; `summary` at most 20 words, what happened, no adjectives; `confidence` high (register, official notice, the firm's own page), medium (press) or low.

**Note**: only the `known` and `new` rows, Hot first, then by points. One line per signal, the source inline:
```markdown
---
date: <YYYY-MM-DD>
window: <YYYY-MM-DD> – <YYYY-MM-DD>
---
# Signals — <D Mon YYYY>
## Known accounts
- **<Firm>** · <deal stage | champion map | watchlist> · [S<n>] <summary> · <signal date> · valid to <date> · <Hot> · [source](<url>)
## New firms
- **<Firm>** · <domain> · <country> · [S<n>] <summary> · <signal date> · T <x>/20 · O <x>/10 · [source](<url>)

CSV only: outside focus <n> · partners <n> · competitors <n>. Not reachable: <sources, or "none">.
```
No section when it's empty; a week with no signals is a note with one line. Write the snapshot last.

## 6. Reply
At most 4 lines: signals for known accounts (top two, each with its use: pitch now or hook for the next follow-up), new firms for lead research, sources not reachable. In a scheduled run, send it with SendUserMessage. If a source keeps yielding nothing or a signal type keeps producing noise, suggest an edit to `Signal sources.md` or the Signals section; change them only when the user agrees.
