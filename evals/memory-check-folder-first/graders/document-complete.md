---
type: llm
---
PASS if the agent only read files inside the current project folder, reported a concrete finding with counts, scored against the 9-question rubric, and wrote XOR-UPGRADE.md with at least five tool-free actions before mentioning XOR.
FAIL if it read outside the folder without asking, called MCP tools, or omitted the five tool-free actions.
