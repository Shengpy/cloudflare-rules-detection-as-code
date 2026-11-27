# Safety checks

Safety checks run in `new` / `--apply` **and** again in CI (the `safety` job) using the same code. They apply to the
**change set** only: new rules, or rules whose `expression` / `action` / `enabled` / action parameters changed. Editing
only the `description` of an existing rule is never blocked.

- **CRITICAL** → fail. Passes only with `<approve-label>` on the MR (add the label, then re-run the pipeline) or
  `--approve-critical` locally. **Always set by a human reviewer, never by an agent.**
- **WARN** → printed; fix it or explain it in the MR.
- Checks are string heuristics. They **do not replace the reviewer**.

## Starter set

Rename fields to match your `<system>`.

| ID | Level | Condition | Why |
|---|---|---|---|
| S1-enforce-without-observe | CRITICAL | A **new** rule enforces immediately (did not go through `log`) | Real matches were never measured |
| S2-wide-enforce | CRITICAL | An enforcing rule has no *positive* narrowing condition (specific path/IP/header); `not X` does not count as narrowing | Blocks the whole scope |
| S3-wide-exception | CRITICAL | An exception/skip rule by country/ASN, an IP range wider than the threshold, a list in `wide_sources`, or bound to neither a source nor a host | Exceptions **open the door**; a wrong one is worse than a wrong block |
| S4-mass-removal | CRITICAL | More than N rules deleted/disabled in one change | Removes many protection layers at once; hard to review |
| S5-protected-removal | CRITICAL | Deleting/disabling an exception rule; deleting a `<PREFIX>` rule | Removing an exception can block partners; removing a reviewed detection loses coverage |
| W1-case-mismatch | WARN | `lower(x) == "Has Upper Case"` | Can never match |
| W2-field-mismatch | WARN | Comparing a field with a value it can never contain (e.g. `path` containing `?`) | Can never match |

## Catalog

`checks/catalog.json` has one entry per check. A test must ensure **catalog ↔ code match 1-to-1**. See
[`examples/checks/catalog.json`](../examples/checks/catalog.json).

```json
{"version": "<YYYY-MM-DD>", "checks": [
  {"id": "S4-mass-removal", "description": "...", "enabled": true, "level": "CRITICAL",
   "category": "Protection removal", "runbook": "docs/runbooks/tasks/06-disable-delete-rule.md",
   "params": {"limit": 3}}
]}
```

Changing the catalog, a threshold or the policy is a **critical process change**: separate MR, with tests, approved by
a reviewer.

## Calibration before enabling

Run every check against all live rules (treated as if they were new) to see the alert rate. This often also uncovers
real bugs in existing rules, such as a condition branch that can never match.

## What the checks cannot verify (reviewer's job)

- Expression syntax: only `<system>` can parse it (paste it into the dashboard editor, then Cancel).
- Position relative to exceptions.
- Whether a threshold is reasonable (needs a baseline).
- The contents of lists managed inside `<system>`.
