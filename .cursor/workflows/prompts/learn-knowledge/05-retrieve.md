# Step 5 — Explain retrieval

Storage is complete. Before asking to close the task, tell the user how to find this note again:

- File path just written under `./knowledge/` (from step 4).
- `knowledge_search` (MCP **work-agent**) with the topic, title, or tags from the frontmatter — works once the server is enabled.
- Without MCP: `grep -ri "<topic>" knowledge/` or open the file directly by path.
- Any `related` frontmatter links to other notes worth cross-referencing.

Keep this to a few lines — path, one search example, done. Then proceed to the **task-completion-gate** step.
