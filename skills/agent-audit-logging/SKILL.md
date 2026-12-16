---
name: agent-audit-logging
description: "Log agent actions so work can be verified after the fact."
---

# Agent Audit Logging

Log agent actions so work can be verified after the fact.


## Workflow

1. Record task, inputs, tools called, external effects, and verification result.
2. Distinguish started, queued, and finished; report only verified completion.
3. Keep logs free of secret values.

## Falsifiers

- A login success is not a completed task; verify the deliverable.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
