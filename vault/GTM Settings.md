---
updated: YYYY-MM-DD
owner: you@yourcompany.com
---
# GTM Settings

**Fill this note first.** Every skill reads it on every run, so nothing about you, your company or your tools is written into a skill. Change a value here and the next run uses it.

Replace every `<…>` and delete the hints in *italics* once you've filled a line.

## You and your company
| Setting | Value |
|---|---|
| Company | `<Company name>` |
| Product name | `<Product name>` *(the thing you sell; may be the same as the company)* |
| Website | `<https://…>` |
| Sender name | `<Firstname Lastname>` *(who signs every email)* |
| Sender role | `<Founder / CEO / …>` |
| Sending mailbox | `<you@yourcompany.com>` *(the Gmail account the drafts go into)* |
| Home time zone | `<Europe/Berlin>` *(IANA name; used for due dates and scheduled runs)* |
| Home country (public holidays) | `<DE>` |
| Blackout | `<22 Dec – 6 Jan>` *(nothing becomes due inside it; due dates move to the first business day after)* |

## Email sign-off
Exactly as it should appear under every email. The skills paste it as is.
```
Best,
<Firstname>

<Firstname Lastname>
<Company>
```
Gmail signature on drafts: `off` *(on / off; off is safer: the sign-off above is already in the body)*

## Regions
One row per region you sell into. The region decides the pitch folder, the language and what an email may offer ([[Outreach Rules]], "Region decides the offer").

| Region | Countries | Email language | Pitch folder |
|---|---|---|---|
| `<Region A>` | `<US>` | `<English>` | `Pitches/<Region A>/` |
| `<Region B>` | `<DE, AT, CH>` | `<German>` | `Pitches/<Region B>/` |

Unclear region: `<Region B>` *(the stricter one)*.

## CRM (HubSpot)
| Setting | Value |
|---|---|
| HubSpot portal ID | `<12345678>` *(in any HubSpot URL: app.hubspot.com/contacts/<portal ID>/…)* |
| Outreach pipeline ID | `<pipeline ID>` *(see [[Pipeline]] for the stages to create)* |
| Deal record link | `https://app.hubspot.com/contacts/<portal ID>/record/0-3/{dealId}` |
| HubSpot BCC logging address | `<optional: 12345678@bcc.hubspot.com>` *(Settings → Objects → Activities → Logging in HubSpot; when set, every Gmail draft gets it in BCC so the sent email is logged on the contact even without the Chrome extension)* |
| CRM write mode | `ask` *(ask = the skills create records only after your yes in the chat · read-only = never write · stages = the daily follow-up may also move a deal to the next stage once Gmail shows the email was sent)* |

## Email drafts (Gmail)
| Setting | Value |
|---|---|
| Create Gmail drafts | `on` *(on = pitch and follow-up drafts land in your Gmail Drafts, ready to send · off = drafts only as text in the chat and in the vault)* |

The skills **never send** an email. You open Gmail, read the draft, click Send. With the HubSpot Sales extension for Chrome installed and "Log" + "Track" switched on by default, the email is logged and tracked in HubSpot when you send it.

## Data enrichment (Apollo)
| Setting | Value |
|---|---|
| Work-email lookups | `ask` *(ask = the skill asks before spending credits · auto:<n> = scheduled runs may spend up to n credits a day · off)* |
| Phone numbers | `off` *(phone lookups usually cost more; ask or off)* |

## Vault access
| Setting | Value |
|---|---|
| Vault folder name | `<GTM Vault>` *(the skills recognise the vault by this folder name)* |
| Google Drive folder ID | `<optional: the vault folder's ID in Google Drive>` *(lets scheduled runs find it fast when your computer is off)* |

## Focus
Which ICP cards are active, and how many leads a run finds, lives in [[ICP]] → Current focus, not here.
