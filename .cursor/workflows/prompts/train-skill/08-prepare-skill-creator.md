# Step 8 — Prepare skill-creator

Requires: **Skill slug**, **mode** (create or edit), and approved **Composed brief**.

Before invoking the **skill-creator** skill, confirm in chat:

- Skill slug: `<skill-slug>`
- Mode: create new / edit existing
- Brief attached (Situation / Role / Knowledge / Task / Rule)

The next step loads **skill-creator**. Follow it to:

- **Create mode:** author `agent/define-skills/<skill-slug>/SKILL.md` from the composed brief.
- **Edit mode:** update the existing `agent/define-skills/<skill-slug>/SKILL.md` (or `.cursor/skills/<skill-slug>/SKILL.md` if there is no draft copy) in place with the composed brief, preserving unrelated bundled resources.
