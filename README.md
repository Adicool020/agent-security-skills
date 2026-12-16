# agent-security-skills

Security skills for AI agents: supply chain, tool permissions, prompt injection, memory, and approval gates.

## Skills

| Skill | What it covers |
|---|---|
| [skill-supply-chain](skills/skill-supply-chain/SKILL.md) | Audit skills, plugins, hooks, and instruction files an agent loads and trusts. |
| [mcp-tool-poisoning](skills/mcp-tool-poisoning/SKILL.md) | Audit MCP servers for tool poisoning and over-broad grants. |
| [prompt-injection-boundary](skills/prompt-injection-boundary/SKILL.md) | Defend the boundary between user instructions and external content. |
| [agent-memory-poisoning](skills/agent-memory-poisoning/SKILL.md) | Audit agent memory for poisoning and cross-session leakage. |
| [tool-permission-audit](skills/tool-permission-audit/SKILL.md) | Audit agent tool permissions against least privilege. |
| [approval-gate-design](skills/approval-gate-design/SKILL.md) | Design human approval gates that stay meaningful. |
| [secret-handling-agents](skills/secret-handling-agents/SKILL.md) | Handle secrets safely in agent workflows. |
| [agent-audit-logging](skills/agent-audit-logging/SKILL.md) | Log agent actions so work can be verified after the fact. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Authorized testing only. Stay inside program scope, use disposable test accounts and wallets, and never touch real user data or funds.

## License

MIT. See [LICENSE](LICENSE).
