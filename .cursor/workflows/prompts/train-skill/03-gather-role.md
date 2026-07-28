# Step 3 — Role (Q3)

Requires **Q2 Situation** in the Skill build brief.

## AskQuestion (required)

**Title:** `Train skill — role`

**Prompt:**

> What **role** (expert persona) should the AI play when this skill runs? Include seniority, domain, and relevant expertise.
>
> Example: *You are a senior marketing director in infant formula, expert in social-media strategy.*

If **mode = edit**, show the current `Role` section first and ask whether to keep it, replace it, or add to it.

**Options:**

| `id` | Label |
| --- | --- |
| `answer-in-chat` | I'll answer in my next message |

Wait for the user's next message after selection.

## Store

Add to **Skill build brief**:

- **Q3 Role:** (user answer, or unchanged existing text)
