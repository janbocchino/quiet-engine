# Signal watch (weekly)

**When:** Mondays, early (e.g. 7:43) · **Skill:** `gtm-signal-watch`
**Connectors:** Google Drive (vault), HubSpot (read only)

## Prompt
```
Run the gtm-signal-watch skill (load it with the Skill tool) exactly as it describes: scan the sources of the active ICP cards named under Current focus in ICP/ICP.md, check the websites of known accounts, and write the three new files in the vault's SIGNALS folder (the CSV, the note and the snapshot). If gtm-signal-watch can't be found, say so in one message and stop.

Use the computer through device_bash if it is reachable; otherwise use the Google Drive connector for the vault (load its tools with ToolSearch).

This run is read-only on HubSpot, Apollo and Gmail. It writes only the files the skill names, and never edits an earlier file. Sources that refuse or block automated reading are noted and skipped, never routed around.

Nobody is watching this run: don't ask questions, take the most reasonable reading and say which one you took. Send the skill's short reply with SendUserMessage.
```
