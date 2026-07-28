# Draft — train-skill

**Production:** [`.cursor/workflows/discovery/train-skill.yaml`](../../.cursor/workflows/discovery/train-skill.yaml)
**Prompts:** [`.cursor/workflows/prompts/train-skill/`](../../.cursor/workflows/prompts/train-skill/)

Interactive workflow to create a new skill or continue training an existing one, then deploy it and close out the completion gate. Sibling to `build-skill` — the difference is `train-skill` starts by picking an existing skill (or creating a new one) and pre-fills each question from the current `SKILL.md` when editing, so repeated runs refine a skill instead of only producing new ones.

## Steps

1. **Select or create skill** (`01-select-or-create-skill.md`) — AskQuestion: skill name, or browse `.cursor/skills/`. If it exists, load `SKILL.md` (mode = edit); otherwise mode = create.
2. **Situation** (`02-gather-context.md`, Q2) — first-person context; edit mode shows the current `Situation` section first.
3. **Role** (`03-gather-role.md`, Q3) — expert persona; edit mode shows the current `Role` section first.
4. **Knowledge** (`04-gather-knowledge.md`, Q4) — KB paths/topics; edit mode shows the current `Knowledge` section first.
5. **Behavior** (`05-gather-behavior.md`, Q5) — expected outputs/steps/tone; edit mode shows the current `Task`/behavior section first.
6. **Rules** (`06-gather-rules.md`, Q6) — format/tone/limits/compliance; edit mode shows the current `Rule` section first.
7. **Compose skill brief** (`07-compose-skill-brief.md`) — builds the Situation/Role/Knowledge/Task/Rule block; in edit mode, diffs against the existing body and only changes sections the user updated.
8. **Prepare skill-creator** (`08-prepare-skill-creator.md`) — confirms slug + mode + brief before handoff.
9. **Create or update skill** (`skill: skill-creator`) — skill-creator already supports "create new" and "edit existing"; writes `agent/define-skills/<slug>/SKILL.md`.
10. **Deploy** (`09-deploy-skill.md`) — `scripts/deploy-ide-assets.sh` + `scripts/verify-ide-setup.sh --strict` to mirror into `.cursor/skills/<slug>/`.
11. **Task completion gate** (`10-task-completion-gate.md`, shared template) — AskQuestion: **Mark task done** / Not yet / Pause. Only `mark-task-done` triggers `samectx` sync and `retrospective`.

## Notes

- `interactive: true` — steps 1–6 each pause for a chat reply.
- Bundled resources (`scripts/`, `references/`, `assets/`) under an existing skill folder are left untouched unless the Q4/Q5 answers explicitly call for changes there.
- Uses the same Situation/Role/Knowledge/Task/Rule brief shape as `build-skill` (see [`build-skill.md`](build-skill.md)) so the two workflows stay interchangeable in downstream tooling.
