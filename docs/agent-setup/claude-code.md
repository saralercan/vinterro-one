# Claude Code use — public-safe Vinterro One setup

Vinterro One is currently a public repository restricted to policy and bootstrap scaffolding. A root `CLAUDE.md` is intentionally not committed because the repository's safety gate rejects that filename while the repository remains public.

## Local use

When working locally, start Claude Code in the repository and explicitly ask it to read `AGENTS.md` and this document before doing any work. Do not create or commit private configuration, secrets, credentials, product source or confidential architecture in this public repository.

## Dual-agent ownership

- Codex is the default implementation owner.
- Claude Code is the independent reviewer of the exact immutable commit SHA and should remain read-only during review.
- Codex triages valid findings, fixes them and reruns tests.
- The human operator retains release authority.

The canonical dual-agent workflow lives in the private control-plane repository: `saralercan/ercan/docs/standards/CODEX_CLAUDE_DUAL_AGENT_WORKFLOW.md`.

## Runtime and release restrictions

This note does not authorize runtime activation, model/provider calls, queue consumption, database changes, deployments, outbound messages, spending or any other production action. Preserve STANDBY-by-default and operator-command-only semantics. Never claim model execution without direct provider/session receipts.
