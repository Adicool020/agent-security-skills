---
name: tool-permission-audit
description: "Audit agent tool permissions against least privilege."
---

# Tool Permission Audit

Audit agent tool permissions against least privilege.


## Workflow

1. List every tool, its side effects, and which tasks actually need it.
2. Separate read-only from write and external-send capabilities.
3. Check approval requirements for irreversible actions.

## Falsifiers

- Auto-approve tooling that clicks Allow for the user removes the safety gate.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
