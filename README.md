# Cloudflare Rules Detection as Code

A blueprint for managing **Cloudflare WAF custom rules and rate-limiting rules as code**: rules live in Git as
declarative YAML, every change is reviewed, safety-checked and previewed against the live zone, and manual edits made
on the dashboard are detected and absorbed instead of silently overwritten.

The same design works for any system that exposes an **API to read/write an ordered list of rules or config entries**:
other WAF/CDN vendors (Akamai, AWS WAF), firewall policies, SIEM detection rules (Splunk saved searches, Sigma),
alerting rules (Prometheus/vmalert), DNS records, feature flags, IAM policies, and so on.

> This repository is a **template and design document**, not a finished tool. Copy it, fill in the placeholders and
> delete the sections marked *[optional]* that do not apply to you.

## Contents

| Path | What it covers |
|---|---|
| [`README.md`](README.md) | Core ideas, architecture, repo layout, data model, CLI contract, adoption checklist |
| [`docs/safety-checks.md`](docs/safety-checks.md) | Safety checks on the change set (CRITICAL / WARN) and the check catalog |
| [`docs/rule-ordering.md`](docs/rule-ordering.md) | *[optional]* Rule ordering when order has semantics |
| [`docs/runbooks/README.md`](docs/runbooks/README.md) | Invariant principles, risk levels, when to stop and ask |
| [`docs/runbooks/tasks/`](docs/runbooks/tasks/) | One runbook per type of change (create, promote, tune, exception, disable, sync, rollback, emergency) |
| [`docs/security.md`](docs/security.md) | Tokens, secret scanning, git hooks, `sync_and_push.sh` |
| [`docs/ci-pipeline.md`](docs/ci-pipeline.md) | CI pipeline (GitLab example, adaptable to GitHub Actions) |
| [`docs/specs-release-handoff.md`](docs/specs-release-handoff.md) | Specs with review gates, releases, handoff notes, minimum test suite |
| [`examples/`](examples/) | Sample config, rule file, check catalog, audit log line, CI file |

## Placeholders

| Placeholder | Meaning | Example used in this repo |
|---|---|---|
| `<system>` | Target system that holds the real rules | Cloudflare |
| `<tool>` | The repo's CLI | `rulesctl` (`python -m rulesctl`) |
| `<scope>` | Container of rules (tenant / zone / account / index) | zone `example.com` |
| `<kind>` | Rule type; each kind is a separate ordered list | `custom`, `ratelimit` |
| `<PREFIX>` | Mandatory description prefix for rules created from Git | `[GIT]` |
| `<unmanaged>` | Rules continuously written by another automation, not managed by Git | `Auto-block IP - SOAR*` |
| `<ticket>` | Tracking ticket ID | `TICKET-123` |
| `<READ_TOKEN>` / `<WRITE_TOKEN>` | Read-only token / write token | `CF_RULES_READ` / `CF_RULES_WRITE` |
| `<approve-label>` | Merge-request label for approved critical changes | `rules-critical-approved` |
| `<APPLY_SWITCH>` | Switch that allows CI to write to `<system>` | `RULES_APPLY_ENABLED` |

---

## 1. Core ideas

**Git is where changes are reviewed and history is kept; `<system>` remains the final source of truth.** The repo does
not pretend to be the absolute master: people *will* still edit rules on the dashboard. The whole design is about
*detecting and absorbing* manual changes instead of overwriting them.

| # | Idea | Why |
|---|---|---|
| I1 | **Rules are declarative files** (YAML), one file per `<scope>`/`<kind>`; **order in the file = execution order** | Reviewable as a diff; order is part of the semantics, not a display detail |
| I2 | **Stable key `ref`** per rule that never changes | Match Git ↔ `<system>` without relying on system-generated IDs or positions |
| I3 | **Incremental 3-way apply**: diff the file between the previous and the new commit, call the API only for rules *changed in this MR* | Rules created by hand on the dashboard are never deleted; each apply is small and understandable |
| I4 | **Idempotent**: re-running never creates duplicates (exists → update, already gone → skip) | Pipelines can be retried safely |
| I5 | **Pull / reverse sync**: `<system>` → Git on a schedule and before every write | Git always reflects reality; drift becomes visible |
| I6 | **Drift detection**: compare Git with live (added / missing / different / reordered) | Manual edits are never silently overwritten |
| I7 | **Unmanaged rules**: rules owned by another automation are ignored by pull/drift/validate but still included in backups | Two systems never fight over the same rules |
| I8 | **Safety checks on the change set** (not the whole file), with CRITICAL/WARN levels, configured through a catalog | Block dangerous mistakes without nagging about legacy rules |
| I9 | **Human in the loop**: live preview → explicit confirmation → write → read back and verify | No "blind" writes |
| I10 | **Append-only audit log** in the repo for every write made outside CI | Traceability, plus the data needed for rollback (previous expression) |
| I11 | **Separated token permissions**: read-only by default; the write token is used on exactly one path | Limits the blast radius of a leak or mistake |
| I12 | **New rules start in observe mode** (`log` / dry-run / alert-only) and move to enforcement in a separate change backed by data | A wrong rule in production hurts real users |
| I13 | **Task runbooks** are mandatory rules for both humans and AI agents; missing information → stop and ask | Repeatable results, no guessing |

## 2. Architecture

```
                 ┌──────────── MR ─────────────┐
 dev/agent ──►  validate ─► test ─► safety ─► plan (diff + live preview, artifact)
                                                     │ reviewer approves + merges
 main ─────────► validate ─► pull (snapshot live/ = backup) ─► apply* ─► sync (pull again, commit [skip ci])
 schedule ─────► pull ─► sync
                         (* only when <APPLY_SWITCH>=true and the MR changed rules)

 local (alternative write path while CI apply is off):
   pull ─► check YAML == live ─► build change ─► validate ─► safety ─► live preview
        ─► confirm "apply" ─► API write ─► read back + write YAML from live ─► audit/changes.jsonl ─► sync_and_push
```

Choose **one** default write path and state it in the runbook:

| Path | Choose when | Trade-off |
|---|---|---|
| **(a) CI apply after merge** | You have a trusted runner that can hold secrets | Review is mandatory before any write; needs a write token in CI |
| **(b) Local `--apply`** | You do not yet trust CI with a write token, or need speed | Controlled by preview + confirmation + audit log instead of MR; pushing only syncs |

Whichever you pick, **there is no third write path** (other scripts, manual API calls, the dashboard) except
break-glass (see [task 09](docs/runbooks/tasks/09-emergency-change.md)).

## 3. Repository layout (for a real implementation)

```
config/<scopes>.yaml                 # list of scopes + IDs + policy
rules/<scope>/<kind>_rules.yaml      # rules; order in the file = execution order
checks/catalog.json                  # safety checks: id, enabled, level, params, runbook
<tool>/                              # CLI: validate | check | position | new | update | disable | remove
                                     #      pull | plan | apply | drift
audit/changes.jsonl                  # append-only record of every local write
docs/runbooks/README.md              # invariant principles, risk levels, when to ask
docs/runbooks/safety-checks.md       # explanation of every check
docs/runbooks/rule-ordering.md       # [optional] if order has semantics
docs/runbooks/tasks/NN-<task>.md     # one file per type of change
docs/specs/                          # design specs with review gates
docs/handoff/                        # handoff notes per stage
scripts/secret_scan.py               # secret scanning (hook + CI)
scripts/install-hooks.sh             # pre-commit: secret scan; pre-push: drift == 0
scripts/sync_and_push.sh             # pull → validate → test → scan → drift → commit → push
tests/
.gitlab-ci.yml | .github/workflows/
```

## 4. Data model

```yaml
# rules/<scope>/<kind>_rules.yaml
rules:
- ref: <stable_slug>             # REQUIRED, unique within the file, never changes. Rules pulled from <system>
                                 # without a ref use the system ID as their ref.
  description: "<PREFIX> - <what the rule does, no history>"
  enabled: true
  action: log                    # new rules always start in observe mode
  expression: <condition>
  # any other API fields are kept and passed through unchanged
```

```yaml
# config/<scopes>.yaml
policy:
  required_description_prefix: "<PREFIX>"     # only for rules created from Git (ref is not a system ID)
  unmanaged_description_prefixes: ["<unmanaged>"]
  wide_sources: ["<lists that are too broad>"] # parameter for safety checks
scopes:
  - name: <scope>
    id: <id>                                   # optional, looked up by name if empty
    kinds: [<kind1>, <kind2>]
```

Conventions:

- `description` describes the **current logic**; history, reasons and tickets belong in commits / MRs / the audit log.
- `sync` rewrites files in a canonical format ⇒ **YAML comments are lost**; put notes in `description`.
- Temporary rules (pentest, incident) carry an expiry date in the description: `DISABLED <YYYY-MM-DD> - <reason>`,
  `<PREFIX> - EMERGENCY <YYYY-MM-DD> - ...`.

See [`examples/`](examples/) for complete sample files.

## 5. CLI contract

| Command | Writes `<system>`? | What it does | Exit code |
|---|---|---|---|
| `validate` | No | Syntax, unique `ref`, policy (prefix, no unmanaged rules in files), valid catalog | 0/1 |
| `check --base <ref>` | No | Safety checks on the diff `--base` → working tree | 1 on unapproved CRITICAL |
| `position` | No | *[optional]* Suggest a position and list earlier rules that may overlap | 0 |
| `new` | Only with `--apply` | Generate canonical YAML (prefix, `action: log`, slug), validate + check + plan, create branch + commit | 0/1 |
| `update` / `disable` / `remove` | Only with `--apply` | Edit/disable/delete **one** rule through the same safe flow | 0/1 |
| `pull [--out dir] [--include-unmanaged]` | No | `<system>` → YAML | 0/1 |
| `plan --base <ref> [--live]` | No | Diff + live preview; `--detailed-exitcode` | 0 no change / 2 changes / 1 error |
| `apply --plan plan.json [--fail-on-drift]` | **Yes** | Execute the plan, idempotently | 0/1 |
| `drift [--exit-code]` | No | Git vs live: `+` live only, `-` Git only, `~` different, `↕` order | 1 on drift |

Global options go **before** the subcommand: `--scope <name>` (repeatable), `--config`, `--root`, `-v`.

Mapping changes to API calls (fill in for your `<system>`):

| Change in the diff | API call |
|---|---|
| Rule added | `POST <...>/rules` with a position (`after <ref of the previous rule>`) |
| Rule modified | `PATCH <...>/rules/{id}` |
| Rule deleted | `DELETE <...>/rules/{id}` |
| Rule reordered | `PATCH` with the new position |
| Container missing | `PUT <...>/entrypoint` |

### Local `--apply` flow (all 7 steps, in order)

1. **YAML == live**: stop on mismatch and require `pull` first (otherwise positions and backups are wrong).
2. **Validate + safety checks** on exactly this change.
3. **Live preview** (dry-run against the API) + print the exact rule to be written.
4. **Explicit confirmation**: type `apply`; non-interactive runs only via `--yes` *after* the reviewer has read the preview.
5. **Write**; if the API rejects it, nothing changes and the YAML stays as it was.
6. **Read back**: verify the change is really live (expression/action/enabled); rewrite the YAML from live.
7. **Audit**: one JSON line appended to `audit/changes.jsonl`.

```json
{"time": "<ISO-8601 UTC>", "op": "add|update|disable|delete", "by": "<person>", "scope": "<scope>", "kind": "<kind>",
 "ref": "<ref>", "description": "...", "action": "...", "position_in_file": 12, "position_live": 13,
 "ticket": "<ticket>|null", "no_ticket": false, "why": "<reason + numbers>", "approved_critical": false,
 "old_expression": "... (update)", "expression": "... (delete/update)"}
```

A `delete` record must contain `expression`: it is the only copy outside Git history that allows restoring the rule.

## 6. Safety, ordering, runbooks, CI

- Safety checks → [`docs/safety-checks.md`](docs/safety-checks.md)
- Rule ordering → [`docs/rule-ordering.md`](docs/rule-ordering.md)
- Principles, risk levels, task runbooks → [`docs/runbooks/`](docs/runbooks/README.md)
- Secrets, tokens, hooks → [`docs/security.md`](docs/security.md)
- CI pipeline → [`docs/ci-pipeline.md`](docs/ci-pipeline.md)
- Specs, releases, handoff, tests → [`docs/specs-release-handoff.md`](docs/specs-release-handoff.md)

## 7. Adoption checklist

1. [ ] Identify `<system>`, `<scope>`, `<kind>`, ordering semantics, and which field is a natural key → choose `ref`.
2. [ ] List other automations writing to the same rule lists → `unmanaged_description_prefixes`.
3. [ ] Create a read-only token and a separate write token; pick the default write path (§2).
4. [ ] Write the API client with retry/backoff and implement `pull` first; import all existing rules → first commit.
5. [ ] `drift` runs clean on the imported data.
6. [ ] Write the safety checks; **calibrate them against all live rules** before enabling CRITICAL; record any real bugs found.
7. [ ] Write the runbook README (principles, risk levels, when to ask) + the 9 tasks.
8. [ ] Install hooks, secret scanning, `sync_and_push.sh`; protect the main branch.
9. [ ] Test end to end with a harmless observe-mode rule (`<PREFIX> - pipeline test (safe to delete)`), then delete it through the proper flow.
10. [ ] Add a trigger to your AI agent instructions (`CLAUDE.md` / `AGENTS.md`): "before changing `<system>` rules, read `docs/runbooks/`".

## 8. Lessons learned

- People **will** edit by hand on the dashboard: design for drift from day one, and always `pull` before writing or pushing.
- Applying the whole file (instead of incremental changes) deletes hand-made rules. Don't.
- Exception rules are more dangerous than blocking rules: check them more strictly and require an explicit position.
- Adding an approval label does not re-run the pipeline by itself; document "add the label, then run the pipeline".
- Protected CI variables are not available to MR pipelines from unprotected branches ⇒ plans are offline-only unless you
  provide a separate read-only token.
- `sync` normalizes files ⇒ YAML comments are lost; every note belongs in `description`.
- Record positions both in the file and live when unmanaged rules take up slots.
- Running a safety check against existing rules can uncover real bugs (e.g. a condition branch that can never match).
  Report them; don't fix them outside the scope of the change.
- Plan limits of the service (e.g. maximum number of rules) affect the design; record them in `why` when you have to
  merge or delete rules.

## License

[MIT](LICENSE)
