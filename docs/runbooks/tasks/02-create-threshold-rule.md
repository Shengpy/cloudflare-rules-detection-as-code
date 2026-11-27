# Task 02 — Create a threshold rule (rate limit, count)

**Risk level:** Medium — becomes Critical on S1/S2.

## Required inputs (missing → ask)

| Input | Example |
|---|---|
| Scope / ticket | `example.com` / `TICKET-124` |
| Matching expression | `http.request.uri.path eq "/api/login"` |
| Counting characteristic | IP, IP + header, session |
| Threshold and period | 20 requests / 60 s |
| Mitigation timeout | 600 s |

## Preconditions

Same as task 01, plus a baseline of the **request rate per characteristic** (p95/p99, max) over N days.

## Steps

1. `<tool> --scope <scope> new --kind ratelimit ...` with the threshold set above the observed p99, in observe mode.
2. Show the reviewer the baseline distribution and the chosen threshold → **stop**.

## Forbidden

- Choosing a threshold without a baseline; counting on a characteristic that many legitimate users share (NAT, proxies) without discussing it.

## After applying

Compare the matching rate with the baseline after the first day.
