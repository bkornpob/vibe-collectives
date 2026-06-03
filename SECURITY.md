vibe-collectives Security Checklist

Purpose: ensure agents and humans do not accidentally introduce sensitive data.

Quick rules
- Never commit secrets, credentials, API keys, or PII into this repo.
- Avoid embedding absolute local paths in shared artifacts.
- If a file must contain sensitive content, store it outside this repo and reference it by workspace-name only.

Agent write policy
- Agents must run a content-scan before requesting write approval.
- When requesting write permission, include:
  - intent (one line)
  - exact path and filename
  - brief content summary
  - rollback plan (one sentence)

Scan recommendations
- Use automated scanning for common secrets (API keys, AWS keys, private keys).
- Prefer manual review for ambiguous cases.

Retention and backups
- Backups go under `_archived/backups/` and follow naming schema.
- Archived files are append-only; do not edit or delete.

If in doubt: stop and ask the handler.
