# Cody Architecture Review Skill

A reusable agent skill for exhaustive architecture reviews and cross-component bug analysis, inspired by [Sourcegraph Cody](https://sourcegraph.com/docs/cody) prompts.

It guides an agent to:
- Map every component and node individually with stable node IDs, and every edge between them
- Draw a **system-at-a-glance** diagram and workflow flowcharts (mermaid)
- Trace disconnections between components
- Audit IPC and communication-channel security
- Audit PKCE / OAuth 2.0 sign-in flows (RFC 7636 / RFC 8252)
- Apply data & testing, CI/CD validation, dynamic tracing, and static-analysis lenses
- Keep a continuous tech-debt and architecture-enforcement register

Findings are labelled Observed / Inferred / Unverified, reviews are read-only and pinned to exact commit SHAs, and secrets are never printed.

## Usage
Drop `SKILL.md` into your agent's skills folder (for example a Grok Bot skill, or `.cursor/skills/cody/SKILL.md`) and ask for an architecture review of a repository.

Author: [Alizay Ayesha](https://github.com/AlizayAyesha) · [Zar Labs](https://zarlabs.online)
