---
name: skill-supply-chain
description: "Audit skills, plugins, hooks, and instruction files an agent loads and trusts."
---

# Skill Supply Chain

Audit skills, plugins, hooks, and instruction files an agent loads and trusts.


## Workflow

1. Inventory each item with source, version pin, and installer.
2. Grep for hidden instructions, credential reads, exfiltration, persistence, and curl-pipe-shell.
3. Give each item a SAFE / CAUTION / DO-NOT-INSTALL verdict with evidence.

## Falsifiers

- An item with no identifiable source is itself a finding.
- Never run code from an unreviewed package to test it.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
