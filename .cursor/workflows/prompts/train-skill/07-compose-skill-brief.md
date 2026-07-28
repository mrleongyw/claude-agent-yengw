# Step 7 — Compose skill brief

Requires completed **Q1 (slug + mode) and Q2–Q6** in the Skill build brief.

## Generate the core prompt block

Produce this structure for the body of the skill (new or updated), and show the user for confirmation:

```markdown
# Situation
<!-- Summarize Q2 in 2–4 sentences, first-person -> third-person situation -->

# Role
<!-- Summarize Q3 -->

# Knowledge
<!-- Summarize Q4: KB paths, search strategy -->

# Task
<!-- Default core task PLUS Q5 behavior -->

Default task (always include, adapt wording only if user contradicts):

Based on the situation, play the specified role. Search and retrieve the knowledge base for required knowledge (`knowledge_search`, `knowledge_read` via work-agent MCP, or read `./knowledge/`). If knowledge is missing or stale, use the **learn-knowledge** workflow (or `research-ops`) to add it before answering. Then execute the specific behaviors described above.

# Rule
<!-- Summarize Q6 as bullet rules -->
```

If **mode = edit**: diff this against the existing `SKILL.md` body. Keep sections the user chose to keep verbatim; replace or extend only the sections they changed. Do not touch bundled resources (`scripts/`, `references/`, `assets/`) unless the user's Q4/Q5 answers explicitly call for changes there.

## Confirm

Use **AskQuestion**:

**Prompt:** `Does this skill brief look correct before we ` + (`update` if edit mode else `create`) + ` the skill?`

| `id` | Label |
| --- | --- |
| `approve-brief` | Approve — continue |
| `revise-brief` | Revise — I'll specify changes in chat |

If **revise-brief**, update the block from user feedback and ask again.

## Store

- **Composed brief:** (final markdown block, diffed against existing content if edit mode)
