# Task 06 — Disable or delete a rule

**Risk level:** Medium — Critical on S4 (mass removal) or S5 (protected removal).

## Required inputs (missing → ask)

| Input | Example |
|---|---|
| `ref`(s) | `old_scanner_block` |
| Reason | Replaced by `scanner_block_v2` |
| Pause or permanent? | |

## Rules

- **Pause** = disable, with description `DISABLED <YYYY-MM-DD> - <reason>`.
- **Replace** = add the new rule + disable the old one **in the same MR**.
- **Delete** only after the rule has been disabled for at least 30 days.

## Steps

1. `<tool> disable --ref <ref> --reason '<reason>'` or `<tool> remove --ref <ref>`.
2. For deletes, confirm the audit record contains the full `expression`.
3. Show the reviewer → **stop**.

## After applying

Make sure no traffic that the rule used to stop is now getting through unexpectedly.
