---
name: "vibe-collectives-agents"
version: "1.0.0"
author: ">dr.kb<"
date: "2026-06-03"
license: MIT
description: "Agent governance and workspace policies for the vibe-collectives hub (archived, drafts, releases)."
---

# vibe-collectives — Agent Guide

Purpose: a small hub for multiverse-lib collections used as a staging area for drafts, archival copies, and selected releases intended for later agent workflows.

Root path: c:/Users/KBhir/Work/shared_kali_sabby/vibe-collectives

## Intents
- Collect outputs and artifacts that support future agentic workflows and experiments.
- Provide a lightweight staging flow: `drafts/` → `releases/` with ` _archived/` for retention-only items.

## Structure
- `_archived/` — immutable archival drops; local commit only.
- `drafts/` — experiments, work-in-progress; commit locally and push to private remotes as appropriate.
- `releases/` — curated, approved artifacts mirrored/ported from `drafts/` when ready.

## Security & Data Policy
- No sensitive data allowed in this repo or any of its subfolders.
- Do not store secrets, credentials, or PII in any location here.
- Use workspace-name mappings when referring to other workspaces (e.g., `PAMverse`, `handoff_pit`, `hermes-pamverse`) — avoid absolute local paths in shared artifacts.

## Agent Action Policy
- Read: allowed for human handlers and agents with read intent.
- Create/Modify/Delete/Move: require explicit agent co-approval from the human handler before performing.
- Any agent that intends to write into this repo must present a short plan and receive explicit permission from the handler.

## Naming & Drop Rules
- Files dropped into `_archived/` must follow the naming schema: `1-YYYYMMDD-HHMM-<topic>-vN.md` and are append-only.
- Drafts should include a short METADATA header (YAML or plain text) with `author`, `date`, `intent`, and `next_steps`.

## Agent Instructions
1. Read this file before creating or appending any report or artifact.
2. Verify target folder and naming schema before creating files.
3. Create new entries only; do not edit or delete existing archived drops. For corrections, create a new versioned file linking the prior entry.
4. When requesting write permission, present: intent, exact path, proposed filename, and a one-line rollback plan.

## Check Loop
Before any write operation, confirm:
1. Is the filename matching the naming schema?
2. Is this a new file (no existing file with that name)?
3. Does the content meet the `no-sensitive-data` rule?
4. Has the human handler approved the action?

If any answer is no → stop and ask the handler.

## Useful Links
- Local hub path: `vibe-collectives/`

## Notes
- This file is the canonical agent-facing policy for the `vibe-collectives` hub. Keep changes minimal and intentional. When in doubt, ask the handler.

