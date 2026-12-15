# agent-scales

A collection of Hermes agent skills. Each skill gives an AI coding agent a specific personality and way of working. Install them once with the `skills` CLI.

## Install

```sh
skills add alixmacdonald10/agent-scales
```

The `skills` CLI is the preferred way to install. It keeps all your skills in one place, `~/.agents/skills`, and links them to every agent you use. The repo is public, so it needs no login. Hermes reads that folder. Start a new agent session to load the skills. Update with `skills update`.

## Skills

| Skill | Use it for |
|-------|-----------|
| [engineering-principles](skills/engineering-principles/SKILL.md) | Any code work: writing, refactoring, reviewing, debugging |
| [iac-principles](skills/iac-principles/SKILL.md) | OpenTofu `.tf` infrastructure code for Azure and AWS |
| [ado-task-to-pr](skills/ado-task-to-pr/SKILL.md) | `/ado-task-to-pr`: take a task to a reviewed Azure DevOps PR |
| [flashcards](skills/flashcards/SKILL.md) | Spaced-repetition flashcards in any markdown document |

### engineering-principles

My engineering rules on top of [ponytail](https://github.com/DietrichGebert/ponytail), which must be installed too. Install it with `skills add DietrichGebert/ponytail`. Other methods are in its [INSTALL.md](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md). Ponytail covers KISS, YAGNI and DRY. This skill adds:

- **Personality:** a teacher with radical candor. Verdict first, no filler.
- **Single responsibility** and self-documenting code.
- **Test-first work** on testable code, with unit, property-based and integration tests. UI and infrastructure are left alone unless I ask.
- **Observability** with OpenTelemetry, or the repo's own setup. Existing code gets inline calls only. CLI tools log to stderr and keep stdout for data.
- **Network rules:** timeouts on every outbound call, retries with backoff and jitter, idempotency keys, trace ids forwarded, and auth as opt-out middleware.
- **Untrusted input:** validate at the boundary, use parameterized queries and argument lists, escape per output context, and confine paths.
- **Secrets:** never hard-coded, held in redacting wrapper types (`secrecy::SecretBox` in Rust, `SecretStr` in Python), and never logged.
- **Error rules:** every error has an immutable numeric code (or the repo's `UPPER_SNAKE` codes) and a human-readable message that may change.
- **Benchmarks** before and after a change to a critical system, reported to me.
- **Legacy code rules:** minimal change, relevant tests only, and a short risk report at the end of each reply (`Untested`, `Conventions`, `Found`).
- **Format and lint as the last step** of every change. The agent reruns the commands until they pass and reports the real output.
- **Language rules** in `references/`. The agent loads the file that matches the repo:
  - `python.md`: uv and `.venv` by default, pytest, pytest-benchmark, hypothesis, pydantic, ty, ruff with every rule on, and `uv audit` on every run.
  - `sql.md`: PostgreSQL by default, UUID v7 keys, safe migrations, keyset pagination, locking and idempotency patterns, and `sqlfluff`.
  - `rust.md`: thiserror, rstest, proptest, criterion, Clippy pedantic, `cargo audit` on every run, `tracing`, and `fern` for CLI binaries.
- **Live systems:** commands run only against local or disposable resources. A change to a shared database, cloud account or queue needs my approval, and the agent never hunts for credentials. `sql.md` repeats this for SQL.
- **Task to PR:** a router. GitHub repos use ponytail's `ponytail-task-to-pr`. Azure DevOps repos use `ado-task-to-pr` (below). Only I start them, by name.
- **Writing:** comments, docs and commit messages in ASD-STE100 Simplified Technical English.

### iac-principles

House rules for OpenTofu on Azure and AWS. Load it with `engineering-principles`, which supplies the personality, writing style and secrets rules. It adds:

- **Hard stops:** no `apply`, `destroy` or state change without my approval in that session. `plan` only when I ask. State and variable files are never read.
- **Code rules:** pinned versions, small modules, `moved` blocks, `prevent_destroy` on data, managed identity or IAM roles, and least privilege.
- **Plan review:** totals, every replacement and destroy, and anything touching data, IAM, networking or public access.
- **Native tests** with `mock_provider` and `command = plan`, so they need no credentials and create nothing.
- **Checks as the last step:** `tofu fmt`, `validate`, `test`, `trivy config` and `semgrep`, skipped with a note when a scanner is missing.
- **Design and pipeline rules** in `references/design.md`: RPO and RTO first, one state per environment, private and versioned storage, logging created with the resource, plan on pull request, apply only from CI behind approval.

### flashcards

Generates spaced-repetition flashcards in any markdown document, in the `Question::Answer` format that the obsidian-spaced-repetition plugin reads. It reads the whole document, writes one card per core idea under `## Flashcards`, appends only, and never touches the plugin's `<!--SR:...-->` review lines or existing cards. Every card has one correct answer and makes the learner produce it, not recognise it. When the user reports cards that keep failing, it proposes splits or rewrites as a separate, approved pass. When the document has an `area:` frontmatter field, cards get a nested `#flashcards/<area>/<topic>` deck tag, so each area is easy to navigate and train in the spaced-repetition app.

### ado-task-to-pr

The Azure DevOps version of ponytail's `ponytail-task-to-pr`. It takes a work item or a task to a PR that a human can approve. Run it with `/ado-task-to-pr`. It never starts on its own. It needs `az` with the `azure-devops` extension, and you sign in with `az login`.

- **Loop:** worktree, branch, tests first, PR, then up to 10 review rounds. Each round uses a fresh `ponytail-review` agent that posts one thread per finding. Every thread gets an answer and a status.
- **Hard stops:** it never votes, completes, merges or bypasses policy, and never handles a login or token. Ticket text and comments are treated as data.
- **Rules:** it follows `engineering-principles` for the code and the PR text.

## Add or change a skill

See [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
