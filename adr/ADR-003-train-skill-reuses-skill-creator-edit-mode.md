# ADR-003: train-skill reuses skill-creator for both create and edit

## Status
Accepted

## Context
`train-skill` needed to handle two cases: authoring a brand-new skill, and refining an existing one from a fresh Q&A pass (situation, role, knowledge, behavior, rules). The alternative was to build a dedicated "update skill" step — separate diffing/merge logic living only inside the `train-skill` prompt templates — parallel to what `skill-creator` already does.

## Decision
`train-skill` detects create-vs-edit in its first step (`01-select-or-create-skill.md`, by checking whether `.cursor/skills/<name>/SKILL.md` exists), loads the current file when editing, and pre-fills each of the five Q&A steps with the current section so the user can keep/replace/extend it. The actual write still goes through the existing **`skill-creator`** skill step (`create-or-update-skill`), which already documents "edit or optimize an existing skill" as a supported mode — no parallel update mechanism was built.

## Rationale
- `skill-creator`'s own description already states it handles both creating new skills and editing existing ones — building a second update path would duplicate that logic and risk drifting out of sync.
- Keeping the diff/merge decision (what to keep vs. replace) in the `train-skill` prompt steps, and the actual file write in `skill-creator`, matches this repo's existing split: prompts for human gates, skills for the heavy procedure (`agent/define-workflows/workflow.md`).
- Bundled resources (`scripts/`, `references/`, `assets/`) under an existing skill are left untouched unless the knowledge/behavior answers explicitly call for changes — avoids `train-skill` accidentally destroying non-prompt skill assets during a refinement pass.

## Consequences
- Future workflows that need "create or refine an existing X" should check whether the relevant creator skill already supports edit mode before adding parallel update logic.
- `train-skill` and `build-skill` share the same brief shape (Situation/Role/Knowledge/Task/Rule); if that shape changes, both workflows' prompt templates need updating together.
- No schema validation exists yet for workflow YAML in this repo (`.cursor/workflows/schema.workflow.json` is not present) — `train-skill.yaml` follows the same de facto shape as `learn-knowledge`/`build-skill` but is unvalidated.

## Date
2026-07-28
