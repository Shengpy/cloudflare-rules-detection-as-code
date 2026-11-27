# Task 04 — Tune expression / threshold / exclusion

**Risk level:** Medium — Critical if the result triggers S2/S3.

## Required inputs (missing → ask)

| Input | Example |
|---|---|
| `ref` | `api_login_rate` |
| Problem | False positives from a monitoring service |
| Proposed change | Narrowest possible exclusion |

## Steps

1. Measure before/after **in the same query, over the same time window**.
2. Use the narrowest exclusion possible.
3. `<tool> update --ref <ref> --expression '<new>' --description '<new logic>'`: rewrite the description to match the new logic; **never change `ref`**.
4. Show the reviewer the before/after numbers → **stop**.

## Forbidden

- Broad exclusions (whole country/ASN) to fix a single false positive.

## After applying

Confirm the false positives are gone and detections still fire on the known positive sample.
