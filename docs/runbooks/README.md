# Runbooks: principles and risk levels

This file is **mandatory policy** for humans and AI agents. If it conflicts with another document, the runbook wins.
For any situation the runbook does not cover → **stop and ask**.

## Invariant principles

| # | Principle |
|---|---|
| P1 | Only one (or two, behind a switch) write paths to `<system>`. Every other command uses `<READ_TOKEN>` |
| P2 | Create rules with `<tool> new`, never by hand-writing YAML |
| P3 | New rules run in observe mode for N days and move to enforcement in a separate change backed by data |
| P4 | Every change has a `<ticket>` (MR title, first line of the MR description, commit body, audit log) |
| P5 | Agents never merge, never push directly to the main branch, never force-push, never run pipelines on main unless asked |
| P6 | Never modify unmanaged rules through Git |
| P7 | Never put secrets in YAML, commits, MRs or chat |
| P8 | No "while I'm here" edits to rules outside the scope; report them instead |
| P9 | Every baseline query is printed before it runs |

## Risk levels

| Level | Examples | Requirements |
|---|---|---|
| Low | Observe-mode rule; description edit | validate + check pass, 1 reviewer |
| Medium | Observe → enforce on a narrow scope; threshold change; narrow exclusion | Baseline/match numbers in the MR |
| Critical | Anything that triggers a CRITICAL check ([safety-checks.md](../safety-checks.md)) | **Verbal** confirmation from the reviewer for this exact change + `<approve-label>` + reason/impact in the MR |

## When to stop and ask

- A required input is missing.
- A check reports CRITICAL.
- There is drift on the rule you need to change.
- The baseline shows legitimate sources would be affected.
- The rule exists only live, or is unmanaged.
- Someone asks for an emergency edit on the dashboard.
- You are unsure about the position.

## Tasks

| File | Task |
|---|---|
| [01-create-rule.md](tasks/01-create-rule.md) | Create a new rule (observe mode) |
| [02-create-threshold-rule.md](tasks/02-create-threshold-rule.md) | Create a threshold rule (rate limit, count) |
| [03-promote-observe-to-enforce.md](tasks/03-promote-observe-to-enforce.md) | Observe → enforce |
| [04-tune-rule.md](tasks/04-tune-rule.md) | Tune expression / threshold / exclusion |
| [05-create-exception-rule.md](tasks/05-create-exception-rule.md) | Create an exception (skip/allowlist) |
| [06-disable-delete-rule.md](tasks/06-disable-delete-rule.md) | Disable or delete |
| [07-sync-and-drift.md](tasks/07-sync-and-drift.md) | Sync manual edits back to Git, handle drift |
| [08-rollback.md](tasks/08-rollback.md) | Rollback |
| [09-emergency-change.md](tasks/09-emergency-change.md) | Break-glass |

New task files start from [`_TEMPLATE.md`](tasks/_TEMPLATE.md).
