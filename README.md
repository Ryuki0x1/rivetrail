# Self-Hosted Business Blueprint

An open skill that helps businesses turn workflow problems into practical software and automation ideas, evaluate self-hosted options, and plan or build solutions they can operate.

## What it helps with

- Find opportunities to reduce repetitive work and prioritize them.
- Map a process, its exceptions, and where people should make decisions.
- Compare self-hosted software, custom services, and managed alternatives using current evidence.
- Plan deployment, access, maintenance, backups, recovery, and handover.
- Implement and test a solution when the agent has the necessary tools and authorization.

### Example prompts

> We are a small service business. We track leads in spreadsheets and miss follow-ups. Suggest three practical improvements, including a self-hosted option and its operating costs.

> Design a self-hosted booking and inquiry workflow for a small hotel. Explain which parts need human review, the infrastructure required, and how to recover from a failure.

> We already run a VPS. Compare suitable self-hosted options for our customer support process and produce a staged implementation plan.

## Install

Copy the complete `skills/self-hosted-business-blueprint` folder into the project skill directory for your agent. For Codex, this can be `.agents/skills/`; for Claude Code, `.claude/skills/`. Start a new session and ask the agent to use `self-hosted-business-blueprint`. Consult your agent's documentation for its current discovery and installation behavior.

## Scope

This is an instruction-based agent skill, not a hosted platform or a collection of preconfigured integrations. It does not itself deploy services or connect to accounts. An agent needs suitable tools, permissions, credentials, and testing to implement an automation. Recommendations and cost estimates require verification against the actual requirements.

## License

MIT. See [LICENSE](LICENSE).
