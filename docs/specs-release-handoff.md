# Specs, releases, handoff and tests

## Specs

Every significant change to the tool or the process gets a spec in `docs/specs/<slug>` with a review gate.
Sections: Changelog · Context · Requirements (R-1…) · Design · Tasks · Verification · Open Questions · References · Reviewer Log.

## Releases

One commit per stage: `vX.Y.Z: <summary> (<spec slug>)`; the owner tags it after merge.

## Handoff notes

`docs/handoff/<slug>-stage-N-done.md` contains:

- Table of changed files (LOC, what changed).
- **Exit gate** with commands and their real output (`pytest → N passed`, `validate → OK`, `drift → No drift.`).
- **What has not been verified.**
- Remaining work.

## Minimum test suite

| Group | Tests |
|---|---|
| Model | Parse/validate YAML, duplicate `ref`, prefix, unmanaged rule in a file is rejected |
| Diff/plan | add/update/delete/reorder produce the right ops; hand-made rules are untouched; idempotent on re-run |
| Safety | One positive and one negative case per check; negation is not narrowing; **catalog ↔ code 1-to-1**; params take effect |
| Position | Position suggestion per rule type; exceptions require `--before`; catch-all detected |
| CLI e2e | `new` (with/without git), dirty tree rejected, `--apply` stops when YAML ≠ live, no TTY requires `--yes` |
| Pull/drift | Unmanaged rules ignored, `--include-unmanaged` keeps them, drift reports all 4 kinds |

The API client is mocked; no test ever calls the real `<system>`.
