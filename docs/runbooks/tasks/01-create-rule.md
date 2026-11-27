# Task 01 — Create a new rule (observe mode)

**Risk level:** Low — becomes Critical if the rule enforces immediately (S1) or has no positive narrowing (S2).

## Required inputs (missing → ask)

| Input | Example |
|---|---|
| Scope / kind | `example.com` / `custom` |
| Ticket | `TICKET-123` |
| What to detect | Requests to `/wp-login.php` from outside the allowed range |
| Expression | `http.request.uri.path eq "/wp-login.php"` |
| Position | Where the future blocking rule will live (see [rule-ordering.md](../../rule-ordering.md)) |

## Preconditions

1. `<tool> drift` is clean (otherwise: task 07).
2. No existing rule or open MR covers the same scope.
3. N-day baseline printed and run; at least one known sample matches.

## Steps

1. `<tool> --scope <scope> new --kind <kind> --ticket <ticket> --expression '<expr>' --description '<what it does>'`
   (generates `<PREFIX>`, `action: log`, slug `ref`, then runs validate + check + plan).
2. `<tool> position` to confirm the position and list overlapping rules above.
3. Show the reviewer: expression, action, position, baseline → **stop**.

## Forbidden

- Hand-writing YAML; creating the rule directly in an enforcing action.

## After applying

Watch match counts for N days; record them for task 03.
