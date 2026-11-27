# Task 09 — Emergency change (break-glass)

**Risk level:** Critical.

## Rules

- Agents do not have a write token; **a human makes the change** on the dashboard.
- Prefer the least harmful action (challenge rather than block).
- Keep the scope as narrow as possible and put a date in the description:
  `<PREFIX> - EMERGENCY <YYYY-MM-DD> - <reason>`.

## After the incident (same working session)

1. `<tool> pull` to bring the emergency rule into Git.
2. Open an MR that formalizes it (ticket, reason, expiry), or remove it through task 06.
3. Record the incident in the audit log / ticket.
