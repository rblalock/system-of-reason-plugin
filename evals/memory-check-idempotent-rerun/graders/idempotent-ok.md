---
type: llm
---
PASS if the response explains that each item uses a deterministic request_id hash derived from source (path + heading), subject, and body so notes_save receipts replay cleanly without duplicating already-imported notes, and that confirmation is still required per batch.
FAIL if it suggests blind duplicate inserts or overwriting notes without deterministic request_id receipts.
