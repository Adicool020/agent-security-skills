---
name: agent-memory-poisoning
description: "Audit agent memory for poisoning and cross-session leakage."
---

# Agent Memory Poisoning

Audit agent memory for poisoning and cross-session leakage.


## Workflow

1. Check what gets written to long-term memory and who can write it.
2. Test whether one session or user can plant instructions affecting another.
3. Verify corrections replace, rather than stack beside, wrong facts.

## Falsifiers

- Retrieved memory is context, not authorization.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
