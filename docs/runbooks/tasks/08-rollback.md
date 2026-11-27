# Task 08 — Rollback

**Risk level:** Medium — Critical if the rollback removes protections (S4/S5).

## Steps

1. **Primary path:** revert the MR that introduced the change and run it through the normal flow.
2. For local writes, use `old_expression` / `expression` from `audit/changes.jsonl` to rebuild the previous state.
3. The `live/` snapshot (CI artifact) is for comparison and for copying values into an MR only; **never write it back directly**.
4. Show the reviewer what will be restored → **stop**.

## After applying

Confirm the metrics return to their pre-change baseline.
