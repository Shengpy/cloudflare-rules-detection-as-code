# CI pipeline

GitLab example; translate to GitHub Actions equivalently. Full file: [`examples/ci/.gitlab-ci.yml`](../examples/ci/.gitlab-ci.yml).

| Job | Stage | Runs on | What it does |
|---|---|---|---|
| `validate` | validate | MR + main | `<tool> validate` |
| `test` | validate | MR | `pytest -q` |
| `secret-scan` | validate | MR + main | Scans every tracked file |
| `safety` | validate | MR | `<tool> check --base auto`; reads `<approve-label>` from the MR labels |
| `plan` | plan | MR | Diff + live preview, saved as artifacts (30 days) |
| `pull` | pull | main | Snapshot of live (incl. unmanaged) = backup artifact (90 days) |
| `apply` | apply | main push, only if `<APPLY_SWITCH>=true` | Plans with `--detailed-exitcode`; exit 0 → no API calls; exit 2 → apply |
| `sync` | sync | main | Pull live back into Git, commit `[skip ci]` with a bot token |

Key settings:

- `GIT_DEPTH: "0"`: full history is needed to diff against the pre-merge commit.
- `<APPLY_SWITCH>: "false"` by default: CI does **not** write to `<system>` until you turn it on.
- `resource_group: <system>` on `apply` and `sync`: two pipelines never write at the same time.
- `sync` skips itself when main already has a newer commit (the newer pipeline will sync).

CI variables: `<READ_TOKEN>` / `<WRITE_TOKEN>` (Masked, Protected), `<PUSH_TOKEN>` (only `write_repository`; if absent,
`sync` is skipped), `<APPLY_SWITCH>`, `FAIL_ON_DRIFT`.

Protect the main branch: merge only through MRs, *pipelines must succeed*.
