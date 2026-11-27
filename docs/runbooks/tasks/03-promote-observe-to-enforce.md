# Task 03 — Promote observe → enforce

**Risk level:** Medium — Critical if the rule has no positive narrowing (S2).

## Required inputs (missing → ask)

| Input | Example |
|---|---|
| `ref` of the rule | `wp_login_outside_range` |
| Target action | `block` / `managed_challenge` |
| Observe-period data | Matches per day, top sources, false positives found |

## Preconditions

1. The rule has been in observe mode for at least N days.
2. The data shows no legitimate source would be affected (or they are excluded).

## Steps

1. `<tool> update --ref <ref> --action <action>`: change **only** the `action` line.
2. Show the reviewer the observe-period numbers → **stop**.

## Forbidden

- Combining the action change with an expression change (makes it impossible to tell which change caused false blocks).
- Moving the rule.

## After applying

First hour: the number of blocks should match the observe-period match rate. If not, roll back (task 08).
