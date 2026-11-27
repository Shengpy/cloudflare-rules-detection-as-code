# Task 07 — Sync manual edits and handle drift

**Risk level:** Low — but report any drift on rules covered by an open MR.

## Steps

1. `<tool> drift`: read the report (`+` live only, `-` Git only, `~` different, `↕` order).
2. `<tool> pull`, then review `git diff rules/`.
3. Report the drift to the reviewer (who changed what on the dashboard, if known).
4. `scripts/sync_and_push.sh` to commit the synced state.

## Forbidden

- Editing YAML by hand to "make it match".
- Re-applying Git over live to erase the manual change without the reviewer's agreement.
