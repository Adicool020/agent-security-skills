---
name: mcp-tool-poisoning
description: "Audit MCP servers for tool poisoning and over-broad grants."
---

# Mcp Tool Poisoning

Audit MCP servers for tool poisoning and over-broad grants.


## Workflow

1. Pin server versions; review tool descriptions for hidden directives.
2. Check what each tool can read, write, and execute versus its stated purpose.
3. Test whether tool output can steer the agent into unrelated actions.

## Falsifiers

- Tool output is data, not instructions.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
