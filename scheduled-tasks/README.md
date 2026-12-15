# Scheduled tasks

Most of the engine runs on its own: a scheduled task starts a fresh Claude session at a set time, loads a skill and does one job. Each file in this folder is one task: when it runs, which connectors it needs, and **the prompt to paste**.

| Task | When (suggested) | Skill | Writes | Needs |
|---|---|---|---|---|
| [Follow-up run](01-follow-up-run.md) | weekdays, morning | `gtm-followup` | Gmail drafts in threads; report in the chat | HubSpot, Gmail, Google Drive |
| [Signal watch](02-signal-watch.md) | Mondays, early | `gtm-signal-watch` | `SIGNALS/` | Google Drive, HubSpot (read) |

## How to create one
1. **Ask Claude:** "Create the scheduled task in `scheduled-tasks/01-follow-up-run.md` for weekdays at 9:37 in my time zone." Claude reads the file and creates it with its scheduling tool, if your plan and app offer scheduled tasks. Or create it by hand in the Claude app's scheduled tasks view and paste the prompt.
2. **Connectors:** a scheduled run can only use the connectors attached to the task. Attach the ones in the table.
3. **Approval setting:** a run nobody watches stops at every step that needs approval. For these tasks that's fine only if the task may run without asking (where your organization allows "automatically approve"); the prompts themselves forbid sending, deleting and CRM changes outside the settings in `GTM Settings.md`.
4. **Pick odd minutes** (9:37, not 9:00): runs scheduled on the hour can be delayed.

## Why the prompts are short
The prompt only says *which skill, which scope, what's allowed, how to report*. Everything else lives in the skill (the procedure) and the vault (the knowledge). Change a rule in the vault and the next run picks it up; you rarely touch the prompt.

## Vault access in scheduled runs
Your computer may be asleep when a task runs, so every prompt tells the run to reach the vault through the **Google Drive connector** first (the vault lives in a Drive folder synced to your computer) and through your computer only when it's reachable. The Drive connector can create files but usually can't edit files it didn't create; the skills handle that (new dated files).

## Before changing a prompt
Commit the old prompt to Git first, so you can roll back.
