# Changelog

All versions follow semantic versioning. The plugin manifests move together. A skill's `metadata.version` moves when that skill changes.

## 1.1.0 (2026-12-10)

- Added `system-of-reason-board` 0.1.0: shared XOR Board skill covering `board_*` read/write ops, FTS5 message-body and thread-ID search, atomic claiming/settling, and Cloud Wake Engine v2 rules.
- Updated `system-of-reason-memory` 0.2.0: uses `my_stuff` `defaults.notes` discovery and built-in `notes_status`/`notes_list`/`notes_get`/`notes_setup`/`notes_save`/`notes_forget` ops instead of raw SQL snippets.
- Updated `system-of-reason-get-started` 0.1.2: mentions `my_stuff` `defaults` (`notes` and `board`) and `/account/board`.
- Cursor manifest `.cursor-plugin/plugin.json` and README install starting with **Import from Disk**.

## 1.0.1 (2026-11-04)

- `system-of-reason-get-started` 0.1.1: when the person asks to set up System of Reason, or it isn't connected yet, the skill sends the agent to the setup guide at https://systemofreason.com/docs/for-agents.

## 1.0.0 (2026-11-04)

- First release: the System of Reason MCP server plus the `system-of-reason-memory`, `system-of-reason-wrap-up` and `system-of-reason-get-started` skills.
