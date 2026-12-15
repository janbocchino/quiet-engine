# Install

The installer is a prompt: open **Claude Code** in this folder and say

```
Install Quiet Engine (follow INSTALL.md)
```

Claude Code then works through the steps below with you. Everything here is written as instructions for Claude.

---

## Instructions for Claude

Work through these steps in order. Ask before anything that overwrites existing files. Keep the user informed in one short line per step.

### 1. Check the basics
- Confirm the current directory is this repository (it contains `skills/`, `vault/`, `scheduled-tasks/`).
- Ask the user, in one question round:
  1. **Where should the vault live?** Recommend a folder inside their synced Google Drive (e.g. `~/Library/CloudStorage/GoogleDrive-<account>/My Drive/GTM Vault` on macOS), because scheduled runs read the vault through the Google Drive connector while their computer is off. List the Google Drive folders you can see under `~/Library/CloudStorage/` (macOS) or ask for a path.
  2. **Where do they run the daily work?** The Claude app (web or desktop, where connectors and scheduled tasks live), Claude Code, or both. Default: both.

### 2. Install the skills
- **Claude Code:** copy every folder in `skills/` to `~/.claude/skills/<name>/`. If a skill with the same name already exists there, show the difference and ask before replacing it; keep a backup as `~/.claude/skills/<name>.bak-<date>/`.
- **Claude app:** package every folder in `skills/` as its own ZIP (the folder at the top of the ZIP, `SKILL.md` inside it) into `dist/` in this repository. Then tell the user to upload each ZIP where the Claude app adds custom skills (in current versions: Settings → Capabilities → Skills), and list the ZIPs. `dist/` is in `.gitignore`.

### 3. Copy the vault
- Copy the contents of `vault/` into the chosen folder. If the folder already has files, list them and ask before writing; never overwrite a note that differs from the template.
- Write the folder name into `GTM Settings.md` → "Vault folder name".
- Tell the user to open the folder in Obsidian ("Open folder as vault").

### 4. Connectors
Tell the user which connectors to connect in the Claude app (Settings → Connectors) and why, in one short table:

| Connector | Needed for |
|---|---|
| Gmail | drafts for every pitch and follow-up; reading replies |
| HubSpot | exclusion list, deals, stages |
| Google Drive | scheduled runs reading the vault while the computer is off |
| Apollo | work emails (credits) |
| Granola | meeting debriefs (optional) |

Plus the HubSpot Sales extension for Chrome (optional) to log and track emails when they're sent from Gmail. If Claude Code itself has MCP servers for some of these, mention that the skills work there too.

### 5. Fill the vault
Hand over to the `gtm-setup` skill: "Now run `gtm-setup`: it interviews you, reads your website, decks and past meetings, fills the vault and creates the HubSpot pipeline on your yes." If the user wants to do it later, point them to `vault/Start here.md`.

### 6. Scheduled tasks
List the tasks in `scheduled-tasks/README.md` with their suggested times converted to the user's time zone. Scheduled tasks live in the Claude app: if this session has a tool to create them, offer to create each one (only on the user's yes, with the prompt from its file); otherwise tell the user to create them in the app, or to ask Claude there: "Create the scheduled task in scheduled-tasks/01-follow-up-run.md".

### 7. Done
End with a short checklist of what was installed where, what the user still has to do (upload ZIPs, connect connectors, run `gtm-setup`, create scheduled tasks), and the first run: `gtm-lead-research` for card 1 (3 companies) → `champion-mapping` → `gtm-pitch` on one person → open Gmail Drafts → send.
