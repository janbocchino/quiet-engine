# Quiet Engine

This repository is Quiet Engine, a reusable go-to-market engine: Claude skills (`skills/`), scheduled-task prompts (`scheduled-tasks/`) and an empty Obsidian vault (`vault/`) that the skills read and write.

- **Install or set up** ("install this", "set up the GTM engine"): follow `INSTALL.md` step by step.
- **Editing a skill:** each skill is one `skills/<name>/SKILL.md`. Skills hold procedure only; anything company-specific belongs in the vault templates, never in a skill. After an edit, re-install the changed skill (INSTALL.md step 2).
- **Never** put a real company, person, client or ID into this repository: the vault ships empty on purpose.
