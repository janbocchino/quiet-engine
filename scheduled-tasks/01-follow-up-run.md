# Follow-up run

**When:** weekdays, morning (e.g. 9:37 in your time zone) · **Skill:** `gtm-followup` (+ `champion-building`)
**Connectors:** HubSpot, Gmail, Google Drive (vault) · optional: Granola

## Prompt
```
Run the gtm-followup skill (load it with the Skill tool) and produce today's follow-up run for the Outreach pipeline: a Gmail draft in its thread for every follow-up email due or reply to answer, the calls and LinkedIn touches due with a ready-to-send LinkedIn message for every DM due, close-outs and Ready to recycle, exactly as the skill describes. Load the champion-building skill too when writing the drafts. If gtm-followup can't be found, say so in one message and stop.

Read the vault first, as section 1 of the skill describes: GTM Settings, every note in Best Practices, the question bank in ICP/ICP.md, the Product notes, Pipeline.md, and for each due deal the person's pitch folder in Pitches/ including touches.md. Use the Google Drive connector for the vault (load its tools with ToolSearch); use the computer only if it is reachable. If the vault can't be read, still send the summary, the deal headers, the calls list and the LinkedIn list, say so at the top, and create no drafts.

Allowed: creating Gmail drafts (never sending them, never deleting or overwriting an existing draft), and HubSpot stage moves only if "CRM write mode" in GTM Settings is "stages". Not allowed: sending any email or message, labelling or archiving mail, any other HubSpot change, writing to the vault except the run note the skill names.

Nobody is watching this run, so do not ask questions: take the most reasonable reading and say which one you took. Deliver the report with the SendUserMessage tool, readable on a phone: one summary message, then one message per deal with an email due, then one message with all LinkedIn DM drafts. Never send the same content twice.
```
