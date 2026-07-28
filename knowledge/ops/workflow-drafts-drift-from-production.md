---
id: workflow-drafts-drift-from-production
title: Draft docs and cross-references drift from production without an explicit check
tags: [workflows, ops, adr, draft-vs-production]
created: "2026-07-28"
updated: "2026-07-28"
source: retrospective
related:
  - adr/ADR-003-train-skill-reuses-skill-creator-edit-mode.md
---

# Draft docs and cross-references drift from production without an explicit check

## Summary

Twice in this repo, a doc referenced something that was never actually created: `agent/define-workflows/README.md` and `workflow.md` both pointed to `agent/define-workflows/learn-knowledge.md`, which didn't exist. Separately, `knowledge/ops/continuous-learning-gate.md` links to `adr/ADR-001-learn-knowledge-completion-gate.md` and `adr/ADR-002-structured-task-done-askquestion.md`, but `./adr/` itself didn't exist until this session — those two ADRs were never written.

## Evidence

- `agent/define-workflows/learn-knowledge.md` was missing; recreated 2026-07-28 while extending the `learn-knowledge` workflow.
- `./adr/` had zero files when this session started, despite `knowledge/ops/continuous-learning-gate.md` (dated 2026-07-27) citing ADR-001 and ADR-002 by name.
- The new `train-skill` ADR was numbered `ADR-003` instead of `ADR-001` specifically to avoid colliding with those two missing-but-referenced slots.

## Lesson / guidance

1. When a retrospective or draft doc references a specific file path (an ADR number, a draft markdown doc), verify the file exists before trusting the reference — a citation is not proof of a write.
2. When promoting a workflow, its draft markdown counterpart in `agent/define-workflows/` is easy to skip; check it exists alongside the production YAML, not just alongside `README.md`'s listing.
3. `ADR-001-learn-knowledge-completion-gate.md` and `ADR-002-structured-task-done-askquestion.md` are still missing as of 2026-07-28 — if their content is still relevant, someone with the original session context should backfill them (this session did not fabricate their content, since it wasn't present to reconstruct accurately).

## Links

- [ADR-003](../../adr/ADR-003-train-skill-reuses-skill-creator-edit-mode.md)
- `agent/define-workflows/learn-knowledge.md` (recreated this session)
- `knowledge/ops/continuous-learning-gate.md` (dangling ADR references, pre-existing)
