# Step 1 — Select or create skill (Q1)

## AskQuestion (required)

**Title:** `Train skill — which skill?`

**Prompt:**

> Which skill do you want to train? Type its **name**, or type **/** to browse existing skills.

**Options:**

| `id` | Label |
| --- | --- |
| `browse` | Browse existing skills (list `.cursor/skills/`) |
| `answer-in-chat` | I'll type the skill name in my next message |

## Branch

- If the user picks **browse** (or types `/`): list the folder names under `.cursor/skills/` (one per line) plus a **`+ new skill`** choice, then wait for their pick.
- Otherwise treat their next message as the skill name (kebab-case).

## Load or create

- If `.cursor/skills/<name>/SKILL.md` exists: read it in full. Mode = **edit**. Extract current `Situation` / `Role` / `Knowledge` / `Task` / `Rule` sections (or equivalent) as the starting point for steps 2–6 — each later question should show the current value and ask what to keep or change, not force a rewrite from scratch.
- If it does not exist: Mode = **create**. Steps 2–6 start blank.

## Store

- **Skill slug:** (validated name, mode = create or edit)
- **Existing brief (if edit mode):** Situation / Role / Knowledge / Task / Rule extracted from current `SKILL.md`
