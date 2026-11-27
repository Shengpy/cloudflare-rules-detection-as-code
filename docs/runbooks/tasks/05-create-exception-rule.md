# Task 05 — Create an exception (skip / allowlist)

**Risk level:** Medium — Critical on S3 (wide exception).

## Required inputs (missing → ask)

| Input | Example |
|---|---|
| Specific source | IP range `203.0.113.0/28`, or a verified bot |
| Owner of the source | Partner team / vendor contact |
| Minimal exemption scope | Host + path, and which rules/phases are skipped |
| Expiry date | `2027-01-31` |
| `--before` | First rule that must not apply to this source |

## Steps

1. `<tool> new --kind custom --action skip --before <ref> ...`: the tool never picks the position for exceptions.
2. Keep logging enabled for exempted requests.
3. Show the reviewer source, owner, scope, expiry, position → **stop**.

## Forbidden

- Exceptions by country/ASN or broad ranges without critical approval; exceptions with no owner or no expiry.

## After applying

Verify the partner traffic passes and nothing else is newly exempted.
