# Step 9 — Deploy skill to IDE

Requires **`agent/define-skills/<skill-slug>/SKILL.md`** (create mode) or the updated skill file (edit mode).

## Deploy

1. Mirror draft into production:
   ```bash
   bash scripts/deploy-ide-assets.sh
   ```
2. Verify:
   ```bash
   bash scripts/verify-ide-setup.sh --strict
   ```
3. Confirm: `.cursor/skills/<skill-slug>/SKILL.md` (or `$IDE_DIR/skills/` per `agent/ide-target`) reflects the change.

Tell the user draft vs runtime paths, and whether this was a create or an update. Continue to **task-completion-gate**.
