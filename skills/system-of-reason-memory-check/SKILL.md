---
name: system-of-reason-memory-check
description: Audits a project folder's AI memory, instruction files, and decision docs against a vendor-neutral rubric, writes a useful local XOR-UPGRADE.md plan (starting with fixes that need no new tool), and optionally imports selected items to System of Reason only after explicit confirmation. Use when the person asks for an AI memory check, memory audit, context hygiene review, or invokes this skill by name. Works with or without System of Reason connected.
license: MIT
compatibility: Works locally in any coding agent with read-only file access; Phase 5 import uses the System of Reason MCP server (https://systemofreason.com/mcp) only when already connected and explicitly approved.
metadata:
  version: "0.1.0"
  homepage: "https://systemofreason.com"
---

# System of Reason AI Memory Check

An honest, read-first audit of how a project keeps AI context, rules, and decisions. The person leaves with a useful document (`XOR-UPGRADE.md`) whether or not they ever connect System of Reason.

## Tone and boundaries

- **Respect what the person already built.** Never sneer at existing files, folders, or workflows. Credit what works well.
- **Say plainly when a folder and git are enough.** If all work stays inside one repository with local coding tools, say so clearly.
- **No fear or hype words.** Avoid alarmist phrasing, urgency tricks, or scoring competitor products.
- **Zero telemetry and zero unasked network calls.** Read only local files until the person explicitly asks to import.
- **Never copy secrets.** If you encounter anything that looks like an API key, token, password, private key, or credential, never write its value into `XOR-UPGRADE.md`, chat output, or any `notes_save` call. Mention only the file path and that a secret-like value was skipped.

## Phase 1: First look (under 60 seconds, current folder only)

Use read-only file tools **strictly inside the current working directory** so the agent triggers no outside-folder permission prompts and makes zero network or MCP calls:

1. Check for instruction and rule files in the working folder:
   - `AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, `GEMINI.md`
   - `.cursor/rules/*`, `.github/copilot-instructions.md`
   - Decision logs, architecture docs, and TODO/roadmap files under `docs/`
2. Count what is present (files, approximate sizes, duplicated instructions across tools, undated decisions or stale TODOs, any unignored secret-like patterns).
3. Give the person **one concrete, factual finding with counts** right away.

## Phase 2: The wider look (opt-in only)

After sharing the Phase 1 finding, offer **once** to inspect home-folder memory stores used by installed apps (for example `~/.claude/projects/*/memory` or global user rules).

- Explain up front that reading outside the project folder will cause the app to ask permission, and explain why.
- If the person says no or skips it, move straight to Phase 3 without asking again.

## Phase 3: Scoring against the pinned rubric

Read `references/rubric.json` (version `1.0.0`, pinned in this skill and published at `https://systemofreason.com/rubric.json`).

- Score each of the nine vendor-neutral questions from `0` to `3` based on what actually works in this setup today:
  1. `reach_across_apps`
  2. `capture_when_decided`
  3. `provenance`
  4. `freshness`
  5. `correction_history`
  6. `work_without_chat`
  7. `agent_handoffs`
  8. `ownership_exit`
  9. `safety`
- Sum the scores (`0` to `27`) and map to the rubric's four tiers (`Scattered`, `One app's memory`, `Shared notes`, `A substrate`).
- Note explicitly which questions a plain folder and git already cover well here.

## Phase 4: Write `XOR-UPGRADE.md`

Write `XOR-UPGRADE.md` in the current project root containing:

1. **Summary and score**: the Phase 1 counts, the 9-question breakdown, total score, and tier.
2. **What already works well**: concrete strengths observed in the repo.
3. **Fixes to make with no new tool first**: **at least five** specific, actionable improvements using plain files and git (for example deduplicating `AGENTS.md`/`CLAUDE.md` via `@AGENTS.md`, adding absolute dates and `Review by: YYYY-MM-DD` lines to time-sensitive decisions, moving stale notes to an archive, or scoping rules).
4. **What System of Reason (XOR) would add** (only where relevant to actual gaps found): cross-app MCP reach across desktop/web/mobile chat apps and coding tools, SQLite notes with atomic `replaces` history, versioned files, Board handoffs, webhook inboxes, schedules, and live shareable pages, linking to `https://systemofreason.com`.
5. **Security note**: list only file paths if any secret-like strings were detected and excluded (never print the values).

The file belongs to the person either way.

## Phase 5: Optional import to System of Reason

Only offer Phase 5 if **System of Reason MCP tools (`my_stuff`, `sql_read`, `sql_write`) are already available** in this session.

- **If System of Reason is not connected:** Do not pretend Phase 5 can run. End cleanly after writing `XOR-UPGRADE.md` and mention `https://systemofreason.com/docs/connect` in one line if they ever want to connect it later.
- **If System of Reason is connected:**
  1. Discover the existing notes database with `my_stuff` (no `project` filter) then `sql_read` `op: "notes_status"`. Never invent KV keys or assume a database location. If `notes_setup` is needed, ask permission first.
  2. Present the exact list of candidate items to import (showing `topic`, `kind`, `subject`, `source`, and a short preview) grouped in small batches.
  3. **Save nothing without an explicit yes for that batch.**
  4. For each confirmed item, call `sql_write` `op: "notes_save"` with:
     - `source`: relative file path from the project root plus the Markdown heading it came from (for example `docs/design.md#Storage`).
     - `request_id`: a deterministic hash of `source + "\n" + subject + "\n" + body` (prefixed `memcheck-`), so re-running the import later replays cleanly and never creates duplicates.
     - `kind`: chosen per item (`decision`, `fact`, `lesson`, `preference`, `status`, `artifact`). For time-sensitive decisions or facts, include a plain line `Review by: YYYY-MM-DD` in `body`.
     - `agent`: the current app's name.
  5. If `notes_save` returns `similar` matches, show them to the person rather than silently superseding or overriding them.
  6. If an item looks like a secret or is refused by the server's secret check, skip it, never echo the secret value, and report only the skipped item's path/subject.
