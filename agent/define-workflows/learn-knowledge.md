# Draft — learn-knowledge

**Production:** [`.cursor/workflows/discovery/learn-knowledge.yaml`](../../.cursor/workflows/discovery/learn-knowledge.yaml)
**Prompts:** [`.cursor/workflows/prompts/learn-knowledge/`](../../.cursor/workflows/prompts/learn-knowledge/)

Interactive workflow that turns an ad-hoc "teach the agent something" request into a durable, deduped `./knowledge/` entry, closed out with the continuous-learning gate.

## Steps

1. **Clarify topic** (`01-clarify-topic.md`) — AskQuestion: "Tell me more about the knowledge you want to learn." User adds detail, links, attachments; all of it becomes user-provided evidence.
2. **Research** (`skill: research-ops`) — search available sources against the user's input; separate sourced facts from inference.
3. **Summarize and confirm** (`02-summarize-confirm.md`) + **revision loop** (`03-revision-loop.md`) — share a short summary, ask "Are you satisfied with the research result? Say yes to confirm or give me feedback," repeat until confirmed. This **yes** authorizes storage only — not task completion.
4. **Store** (`skill: knowledge-ops` + `04-store.md`) — dedupe via `knowledge_search`, write one durable note via `knowledge_write` under `./knowledge/`, tell the user the file path.
5. **Explain retrieval** (`05-retrieve.md`) — short note on finding this again: file path, a `knowledge_search` example, or `grep -ri` fallback without MCP.
6. **Task completion gate** (`06-task-completion-gate.md`, shared template) — AskQuestion: **Mark task done** / Not yet / Pause. Only `mark-task-done` triggers `samectx` sync and `retrospective`.

## Notes

- `interactive: true` — steps span multiple chat turns; the model pauses for user input at steps 1 and 3.
- Step 3's "yes" and step 6's "Mark task done" are deliberately separate confirmations (`99-task-completion-gate.mdc`).
- Steps 5 and 6 were added after the initial cut to close a gap: the workflow stored knowledge but never told the user how to find it again before asking to close the task.
