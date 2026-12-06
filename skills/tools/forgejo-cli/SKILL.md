---
name: forgejo-cli
description: >
  Drive forgejo-cli. Use for Forgejo PRs, reviews, comments, wait loops, or forgejo binary questions.
---

# Forgejo CLI

The `forgejo` binary is a custom **forgejo-cli** for interacting with forgejo servers. It has better coverage of issues, pull requests, comments, reviews, actions runs, packages, including all features in the forgejo swagger/openapi spec. It also has a --wait-until feature for polling for changes.

WHEN waiting on reviews or CI → [references/wait-until.md](references/wait-until.md)

WHEN creating/listing/merging PRs → [references/pull-requests.md](references/pull-requests.md)

WHEN commenting or hitting scanner errors → [references/comments.md](references/comments.md)

BEFORE claiming the binary or a flag is missing, look.

```bash
command -v forgejo
forgejo --version
forgejo status
forgejo <noun> <verb> --help
```

NEVER invent curl-only or git-only Forgejo API workflows as a substitute without
being asked.

NEVER bury `forgejo` in a shell that discards stdout, stderr, or
exit codes.

JSON on **stdout** by default (`--format json`; also `plain`, `ids`). tructured errors on **stderr**. Grammar is `forgejo <noun> <verb>` from server swagger. Global flags: `--server`, `--profile`, `--format`, `--api-version`, `--cacert`, `--insecure`. Pass `--owner` and `--repo` explicitly when profile defaults are null
  (`forgejo config get`).

Prefer `--body-file` with a JSON file. Heavy markdown inline code backticks in
comment bodies trip the portable shell scanner. Plain prose passes. Details:
[references/comments.md](references/comments.md).

## Waiting

`--wait-until '<JMESPath>'` exists on wait-eligible **reads** only. Mutations
reject it. Timeout exits **28** with empty stdout. Interval/timeout are
baked-in (~30s / ~10 min), not CLI flags.

MUST attach `--wait-until` to the forgejo process itself. NEVER wrap wait so
errors disappear, then claim waiting is impossible.

Default review wait uses **non-dismissed** rows (parallel dogfood + push make
raw `length(@)` lie). Details: [references/wait-until.md](references/wait-until.md).

## Example agent loop

```bash
git checkout -b <branch>
# commit…
git push -u origin <branch>

# pr.json: {"base":"main","head":"<branch>","title":"...","body":"..."}
forgejo repos pulls create --owner O --repo R --body-file pr.json
# read number from JSON stdout

forgejo repos pulls reviews list --owner O --repo R --pull N --format json \
  --wait-until 'length([?dismissed==`false`]) >= `1`'

# fix, push, comment (see references/comments.md)
# wait again; for two parallel reviewers use >= `2`
# merge ONLY if the user said merge — see references/pull-requests.md
```

Estate auto-reviewer account is often `forgejo-actions`. Reviews carry
`APPROVED` or `REQUEST_CHANGES`. New commits mark prior bot reviews
`dismissed: true`, `stale: true`.

## Anti-patterns (ban → replacement)

| NEVER | Instead |
|---|---|
| Claim `forgejo` missing without `command -v` | Run discovery law |
| Claim `--wait-until` impossible | `forgejo <cmd> --help`; use on reads; exit 28 = timeout |
| `length(@) > N` after dismiss/parallel jobs | ``length([?dismissed==`false`]) >= `K``` |
| `repos pulls get --pull N` | `get` is `--base`+`--head`; number via create/list/reviews |
| Merge without user ask | Stop after APPROVED; wait for "merge" |
| Hand-roll curl for routine PR/review | `forgejo` noun/verb |
| Hide wait in `$(...)` / pipes that drop exit | Run forgejo as the waited process |
