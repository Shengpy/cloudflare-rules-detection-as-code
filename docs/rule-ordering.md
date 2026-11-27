# Rule ordering *[optional: when order has semantics]*

A wrong position raises no error: the rule is created but **never runs**, or it **opens the door** to sources that
should not be exempted.

- Document what each action does to the rules after it (stop / continue / skip the rest / skip other phases).
- Key consequence: *a rule only sees requests that no rule above it has already blocked or skipped.*
- Define the **canonical layout** of a scope:
  hard "no exception" blocks → trusted exceptions → application rules → unmanaged rules → new rules.

## Default positions

| New rule | Default position |
|---|---|
| Block | End of file (or just before a catch-all exception) |
| "No exception" block | Before the first trusted exception, only when explicitly requested |
| Observe (`log`) | **Exactly where** the blocking rule will live, so the numbers are accurate |
| Exception | **Must** specify `--before <first rule to exempt from>`; the tool never chooses |
| Observe → enforce | Keep the same position |

## Conflicts the tool should list

- **Shadowed**: a blocking rule above matches the same requests.
- **Skipped**: an exception above skips this rule.
- **Overly broad exception**: placed above hard blocks or unmanaged rules.
- **After a catch-all**: never runs.
- **Duplicate** rules.

Unmanaged rules still take up slots live ⇒ print both the file position and the live position, e.g. `#180 (live #181)`.
