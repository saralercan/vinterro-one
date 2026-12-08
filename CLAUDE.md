@AGENTS.md

# Claude Code adapter — Vinterro One

This file intentionally reuses the provider-neutral repository contract above; it is not a second source of truth.

For material engineering work:
1. Keep this repository limited to public-safe policy/scaffolding until repository visibility and migration gates are explicitly completed.
2. Read the shared control-plane contract in `saralercan/ercan/AGENTS.md` and the portable runtime standard when available.
3. For Codex + Claude collaboration, follow `saralercan/ercan/docs/standards/CODEX_CLAUDE_DUAL_AGENT_WORKFLOW.md`.
4. Treat Codex as the default implementation owner and Claude as the independent reviewer unless the operator explicitly assigns another owner.
5. Never claim a Codex/Claude model session or Vinterro One runtime agent executed without direct session/receipt evidence.
6. Preserve STANDBY-by-default, operator-command-only behavior, explicit release approvals, and all security/production gates.

Claude-specific subagents may adapt tool syntax, but must not create a divergent agent inventory or weaken `AGENTS.md`.
