---
name: approval-gate-design
description: "Design human approval gates that stay meaningful."
---

# Approval Gate Design

Design human approval gates that stay meaningful.


## Workflow

1. Gate irreversible, external, and money-moving actions with exact-text approval.
2. Show destination, amount, and payload summary on the approval itself.
3. Keep routine read-only work ungated so approvals keep their signal.

## Falsifiers

- A gate users rubber-stamp is not a gate.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
