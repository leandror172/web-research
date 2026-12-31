---
handle: s20
title: Tracking moved to .tracking/, register schema 2
written: 2026-12-30T21:08:34-03:00
summary: |-
  The repository's tracking files moved from `.claude/` to `.tracking/` (session-tracking v12): from here on each session is a file of its own, and a line of work can be an arc. No arc is open: Phase 4.1 is not begun, and gets one when it is picked up. The commits of July that followed session 19, which no handoff had recorded, are listed here.
---

### Context

The first of the four repositories to migrate, driven from the llm repository (its session-arcs plan, step 5.4), on the branch `chore/migrate-tracking`.

### What Was Done

- chore(tracking): the tracking files move to .tracking/, register schema 2
- docs: the repository's memory audited — stale status, structural claims and index corrected (pull request of 2026-07-21, merged)
- docs: commit the 2026-07-11 field report and backfill its defects as tasks (T-10..T-13)
- docs(field-report): search_topic has no domain-coherence check — T-09
- chore(overlay): ref-indexing v1 -> v4
- chore(overlay): ollama-scaffolding v2 -> v3 (verdict block format)
- chore(session-tracking): pick up the T-59 harvest-boundary fix (overlay v8)
- chore(session-tracking): drop the retired header-previous-logs register role
- chore(session-tracking): overlay v11 — resume.sh is a shim, sections are config
- chore(session-tracking): install overlay v10 — customizable: resume.sh keep-region
- chore(session-tracking): sync overlay v9 handoff-tooling fixes (T-78/T-62/T-61)

### Decisions Made

- No arc at the migration: one line of work, and its next piece is not begun.
- The plan of Phase 3.6 and the memory-layer design keep the old paths they name: they are history.

### Next

- Merge `chore/migrate-tracking`: until then a checkout of `master` still reads `.claude/`, so no handoff from one
- Phase 4.1 — `/research <url>` MCP skill (recommended), or 3.1 (CLI batch, optional): open an arc for it
- (T-04)/(T-05) follow-ups: per-URL pipeline events, event-log replay tooling

### Gotchas

- `.claude/index.md` and `CLAUDE.md` have Windows line ends (CRLF); the tracking files have not. An edit that spans lines there must match `\r\n`.
- `feat/progress-logging` reads as three commits ahead of `master`, but `git cherry` finds all three there already.
