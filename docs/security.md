# Security, secrets and hooks

- `.gitignore`: `.env*`, keys, `plan.*`, `live/`, logs. Snapshots and plans **never** go into the repo.
- `scripts/secret_scan.py`: regexes per secret type (`<system>` tokens, Bearer, PATs, private keys, URLs with passwords,
  generic secret assignments); prints `file:line` + rule name, **never the value**; intentional fixture lines are marked
  `secret-scan: allow`.
- Hooks (installed by `scripts/install-hooks.sh`, because `.git/hooks` is not versioned):
  - `pre-commit`: secret scan on staged files.
  - `pre-push`: `drift --exit-code` must be clean (no read token → push blocked).
- CI scans **every file** in the repo, not just the diff, so anything that slips past local hooks is still caught.
- Read tokens from `.env` with `grep`/`sed`, never `echo` them. CI tokens are Masked + Protected; MRs from unprotected
  branches only get offline plans; for live previews there, use a separate read-only token.
- Scope the write token to exactly the permissions and zones it needs and, *[if possible]*, restrict its egress IPs.
- If the repo holds internal data (hosts, partner IPs, list names), keep it **private** and mark it confidential at the
  top of the README. This public template contains none.

## `scripts/sync_and_push.sh`

Every push goes through this script:

```
1 fetch origin — if origin has commits you don't → stop (rebase first)
2 <tool> pull                     # live may have been edited by hand
3 validate + pytest + secret scan + drift --exit-code
4 commit (default message "chore(rules): sync from <system> (local)")
5 push
```
