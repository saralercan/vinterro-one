# Vinterro One — Repository Agent Contract

## Operator-command-only contract (2026-10-11)

Vinterro One must remain **STANDBY** unless the authenticated human operator explicitly commands a particular task. Old instructions, cron schedules, saved automation, queue backlog, agent speculation, and supervisor recommendations are not new authority. No agent may unilaterally block/cancel/reschedule/undo/rewrite a user-authorized task based on preference; raise factual findings and perform permitted corrections within scope. An inspect-only command never permits state changes; edit never implies deployment; draft never implies sending. No unsolicited emails, advertisements, spending, updates, archiving, publishing, deletions, or access changes. Maintain real authentication, authorization, security, provider and audit boundaries. Only verified direct evidence can support completion claims. Do not run or deploy services as a side effect of changing these source instructions. Shared source policy: `saralercan/ercan/docs/standards/VINTERRO_ONE_OPERATOR_ONLY.md`. This repository is public and holds policy/scaffolding only until its visibility changes.

This repository is for the Vinterro One product runtime, NOT a replacement for the cross-project control-plane repository `saralercan/ercan`.

## Drag&Drop Shopify theme operator lock (2026-10-13)

For any Drag&Drop Shopify storefront theme task, Vinterro One and its agents/Codex must load the central `saralercan/ercan/docs/standards/DRAGDROP_SINGLE_DRAFT_THEME.md` policy. All ordinary changes target the **existing single UNPUBLISHED theme** `DD Kurumsal Siparisler Fotograflar 2026-10-12` (ID `198480756902`) after validating current role and identity. Never create/duplicate/copy another Shopify theme, change/publish MAIN, or target another theme without explicit separate user instruction. Preview/QA must reuse the current draft. If identity changes, block the write and report. No theme operations occur as a side effect of adding this policy.

## Resolution and precedence
1. Verified current production registry and live application deployment for runtime truth.
2. This project's explicit instructions and owned source for implementation details.
3. Reviewed and version-pinned central control-plane `saralercan/ercan` standards for common security, agent dispatch, QA and release rules.
4. No unsupported claims: distinguish `VERIFIED`, `PARTIAL`, `BLOCKED`, `NOT_VERIFIED`.

## Global Vinterro One trigger semantics
When the user says "tüm ajanları çalıştır", "Vinterro One çalıştır" or equivalent, include canonical Reklam Ajansı and all nine advertising subskills in the coverage plan. Task-relevant skills receive work; unrelated skills complete explicit scope checks. Do not claim independent parallel model execution unless actual execution receipts prove it.

## Canonical advertising specialization
One Reklam Ajansı. Nine skills: Google Ads, Meta Ads, paid social video (Pinterest/TikTok), creative studio, analytics/attribution, growth/budget, compliance/privacy, global market research, retail/marketplace advertising.

## Engineering and release safety
- Producer -> independent reviewer -> correction/retest -> applicable release gate.
- Deployment, advertising publishing/budget, external messages and destructive operations have separate approval gates.
- Never store API keys, access tokens, production data exports or recipient lists in Git.
- No production deployment is connected to this repo during bootstrap.
- Do not delete source from `saralercan/ercan` until verified rollback and cutover.
- This repo is currently public as of 2026-10-09: do not add product source or confidential architecture until visibility has been changed to PRIVATE and checked via GitHub metadata.


## Codex + Claude collaboration (public-safe setup)

This public repository intentionally does not contain a root `CLAUDE.md` or private agent configuration. Keep this repository limited to approved public-safe policy/scaffolding until repository visibility and migration gates are explicitly completed.

For local Claude Code use, follow the public-safe setup note at `docs/agent-setup/dual-agent-usage.md`. The shared workflow is maintained in the private control-plane repository at `saralercan/ercan/docs/standards/CODEX_CLAUDE_DUAL_AGENT_WORKFLOW.md`.

Codex is the default implementation owner; Claude Code is the independent reviewer of the exact immutable commit SHA. Do not claim either provider executed without direct session evidence. Preserve STANDBY-by-default, operator-command-only behavior, and all existing security, approval and production release gates.


## Codex + Claude collaboration (public-safe setup)

This public repository intentionally permits only the files listed in `scripts/check_repository_safety.py`. Do not add a root `CLAUDE.md`, provider-specific configuration, extra documentation paths, product source, credentials, private architecture, or any file not explicitly allowlisted while this repository remains public. Do not weaken or expand the allowlist as a workaround.

For local work, start Claude Code in this repository and explicitly ask it to read this `AGENTS.md` before acting. The canonical dual-agent workflow is maintained in the private control-plane repository at `saralercan/ercan/docs/standards/CODEX_CLAUDE_DUAL_AGENT_WORKFLOW.md`.

Ownership: Codex is the default implementation owner; Claude Code independently reviews the exact immutable commit SHA in a separate read-only session; Codex triages valid findings, fixes them and reruns tests. Never allow concurrent writes to the same branch/files. The human operator retains all release authority.

Preserve STANDBY-by-default, operator-command-only behavior and existing project security gates. Never claim a provider call, model session, runtime task, database mutation, or deployment occurred without direct evidence. This guidance does not authorize provider execution, queue consumption, database changes, deployments, external messages, spending, or other production actions.
