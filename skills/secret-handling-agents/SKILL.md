---
name: secret-handling-agents
description: "Handle secrets safely in agent workflows."
---

# Secret Handling Agents

Handle secrets safely in agent workflows.


## Workflow

1. Use a secure vault or connector flow; never collect raw credentials in chat.
2. Keep secrets out of files, logs, memory, and generated code.
3. Use one-time values transiently for the named task, then destroy copies.

## Falsifiers

- A credential in a URL is sent the moment the request is issued.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
