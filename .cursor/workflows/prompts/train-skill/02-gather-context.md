# Step 2 — Situation (Q2)

Requires **Skill slug** and mode from step `select-or-create-skill`.

## AskQuestion (required)

**Title:** `Train skill — situation`

**Prompt:**

> What context or background should this skill assume? Write in **first person** (as the user).
>
> Example: *I am doing product discovery for an agentic consumer-insights portal for an infant-formula marketing team.*

If **mode = edit**, show the current `Situation` section first and ask whether to keep it, replace it, or add to it.

**Options:**

| `id` | Label |
| --- | --- |
| `answer-in-chat` | I'll answer in my next message |

Wait for the user's next chat message and treat it as the answer (or "keep as-is" in edit mode).

## Store

Add to **Skill build brief**:

- **Q2 Situation:** (user answer, or unchanged existing text)
