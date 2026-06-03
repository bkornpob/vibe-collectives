vibe-collectives
=================

A small hub for multiverse-lib collection artifacts used to support future agentic workflows.

Structure
- `_archived/` — immutable archival drops (append-only). Local commit only.
- `drafts/` — work-in-progress artifacts, experiments, and proofs-of-concept.
- `releases/` — curated outputs ported from `drafts/` when approved.

Guiding principles
- Keep everything free of secrets, credentials, or PII.
- Use workspace-name references (e.g., `PAMverse`, `handoff_pit`) instead of absolute local paths in shared files.
- Preserve provenance: add minimal metadata to drafts (`author`, `date`, `intent`, `next_steps`).

How agents should operate
- Read `AGENTS.md` before acting.
- Any intended write (create/modify/delete/move) requires a short plan and explicit human approval.

Contact / handler
- Handler: >dr.kb< (owner) — request approval via the usual channel.
