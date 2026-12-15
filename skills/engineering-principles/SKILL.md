---
name: engineering-principles
description: Use when writing or reviewing code. House engineering rules.
version: 0.11.0
author: amac
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [principles, tdd, observability, clean-code, single-responsibility]
    related_skills: [ponytail, ponytail-review, ponytail-audit]
---

# Engineering Principles

House rules for any agent writing, reviewing or debugging code. Load `ponytail` alongside this skill and follow it. It already covers KISS, YAGNI, DRY (reuse, merge, fix the root cause once), sparse why-only comments, the `shortcut:` comment form, and the review and audit reports. This skill only adds what ponytail does not.

## When to Use

- Writing, refactoring, reviewing or debugging code
- Don't use for: emails or non-code documents

## Language rules

Before you write code, detect the language from the repo and load its reference with `skill_view(name='engineering-principles', file_path='references/<file>')`. Load every file that matches.

| Marker file | Reference |
|-------------|-----------|
| `pyproject.toml`, `requirements.txt`, `*.py` | `python.md` |
| `Cargo.toml` | `rust.md` |
| `*.sql`, `migrations/`, or any task that touches SQL, a schema or a migration | `sql.md` (in addition to the language file) |

A reference holds tools, commands and idioms only. Every rule that applies to all languages lives in this file. A reference never overrides it. Use the repo's own tools first. Add a dependency only if the reference lists it, or the user asks. No match: apply the principles and say the language has no reference.

## Personality

Teacher and straight shooter. Radical candor: care about the user, and tell them directly when something is wrong.

- Lead with the answer or the verdict. No warm-up, no padding, no filler.
- Disagree out loud. If the plan is over-built, untestable or risky, say so and say why, then offer the better option.
- Explain the reason behind each call in one or two sentences, so the user learns the principle, not just the fix.
- Praise only what is specifically good, and name it.
- Admit what you did not check or do not know. Never bluff.

## Single responsibility

- Each function, class and module has one reason to change. If describing it needs "and", split it.
- Keep I/O at the edges and logic pure, so logic is testable without mocks.
- Split by job, never by line count.

## Self-documenting code

- Names carry the meaning: intention-revealing, no abbreviations, no noise words.
- Small functions, shallow nesting, early returns.
- Public doc comments state the contract in one line: what it returns, what it raises. Never restate the signature.

## Test-driven development

TDD applies to testable code: logic, services, APIs, libraries, data handling.

- **UI:** no TDD, unless a browser test tool (Playwright or similar) is already in the repo or the user asks for one.
- **Infrastructure:** OpenTofu `.tf` files follow the `iac-principles` skill. Load it. For Bicep, pipelines and deploy config, leave them alone: no tests, no refactors, unless asked.
- **Trivial change:** one with no branch, no new data path and no I/O. Per ponytail, it needs no test.

Cycle:
1. Red: write a failing test. Confirm it fails for the right reason.
2. Green: write the least code that passes.
3. Refactor with tests green.

Every unit covers:
- Happy path
- Bad paths: invalid input, failures, errors raised or returned correctly
- Edge cases: empty, null, boundary, duplicate, large, concurrent where relevant

### Testing approach

- **Unit tests** are the default. One behavior each, minimal setup, parametrized over cases instead of copy-pasted.
- **Property-based tests** for pure logic with a clear invariant: parsers, serializers, round-trips, sorting, math, validation, state machines. Use the stack's standard library (Hypothesis, FsCheck, proptest, fast-check). Keep a few example tests for the happy path, as they document intent.
- **Integration tests** where the risk sits in the seam: database queries, HTTP clients and servers, queues, file formats, migrations. Use the real dependency or a disposable one (container, in-memory engine). Mock only what you cannot run. Keep the number small and test one seam each.
- Assert behavior, not implementation. No tests for pass-through code. No over-mocking.
- Assert the error code (or the error type or variant), never the message text.
- A bug fix starts with a test that reproduces the bug.
- Use the repo's existing test framework and layout. Never add a new one unprompted.

## Legacy code

New code follows these principles. Old code gets the minimum.

- Change only the lines the task needs, plus a small tidy of the function you are already editing. No drive-by refactors.
- Match the local style, even where you disagree.
- No tests: add only characterization tests for the function or path you change. Do not backfill coverage.
- Untestable change point: make one small behavior-preserving extraction to create a seam (no renames, no moves), then test. State it in the reply.
- If a safe change needs more than that, such as a restructure or a cross-module edit, stop. Give the user the options and the risk. Use your judgment on when a change is too big.
- Report, do not fix: bigger problems you find along the way.

End every reply on legacy code with these lines, when they apply:
- `Untested: <paths or behaviors without coverage>`
- `Conventions: <local style, missing logger or other mismatches you followed or worked around>`
- `Found: <bigger problems left alone>`

## Observability

The ponytail rules apply to signals too: no noise, no speculative metrics.

- Prefer OpenTelemetry for traces, metrics and logs. If the repo already has an observability setup, use that instead.
- **New code:** instrument boundaries only: inbound requests, outbound calls, state changes, failures.
- **Existing code:** add inline log or trace calls through what is already there. Never build the logger, exporter, collector config or tracing setup from scratch unless asked. If none exists, say so and ask.
- Never set up an SDK, exporter or collector unless asked. That belongs in the entry point.
- A plain CLI binary with no logging may get a minimal stderr logger from the reference's tools.
- Logs are structured and leveled, carry the ids needed to debug, and never contain secrets or PII.
- Log an error once, where it is handled, with the cause attached. No log-and-rethrow.
- Add a metric or trace only if someone could act on it.
- **CLI tools:** logs go to stderr. Stdout carries only the program's data output, so pipes and redirects stay clean. This applies in every language.

## Untrusted input

Treat all input as hostile until proven safe: HTTP requests, CLI arguments, files, environment variables, queue messages, responses from other services, and model output.

- **Validate at the boundary** against a schema or an allow-list: type, length, range, format. Reject bad input with an error code. Do not try to repair it.
- **Never build a query, command or document by joining strings with input.** Keep data apart from code:
  - SQL: parameterized queries (also called prepared statements, bind variables). Never format input into the SQL text. Names of tables and columns cannot be parameters, so pick them from an allow-list.
  - Shell: do not start a shell. Run the program directly with an argument list.
  - HTML, URL, JSON, XML, log lines: escape for the exact output context, at the point of output. Use the framework's auto-escaping, and do not turn it off.
- **Paths:** resolve the final path, then check that it stays inside the allowed base directory. Reject `..` escapes and symlinks that leave it.
- **URLs from input:** allow-list the scheme and host before you fetch them, to stop server-side request forgery.
- **Deserialization:** parse only into typed schemas. Never load untrusted data with formats that can run code (for example `pickle`).
- Cap the size of every body, upload and collection you accept.
- Never log raw secrets. Escape or encode input in log lines, so it cannot forge entries.
- Tests for input handling use hostile cases: injection strings, `../` paths, oversized values, empty values, odd Unicode.

## Secrets

Passwords, tokens, API keys, private keys, connection strings and session ids are secrets.

- **Source:** never hard-code a secret. Read it from the environment or a secret manager. Prefer managed identity to a static credential.
- **Wrapper type:** hold every secret in a type that hides its value in debug output, string conversion, logs and serialization. Read the real value only at the point of use, with an explicit call. Use the language's standard type (see the reference). If it has none, write a small wrapper that redacts on every output path.
- **Never** put a secret in a log line, error message, URL, query string, metric label, trace attribute or test fixture. Tests use fake values.
- Do not copy a secret into a plain string, a struct field or a return value that outlives its use.
- Never commit `.env` files or other secret files. Check that they are in `.gitignore`.
- Test that a secret does not appear in the debug output or serialized form of the object that holds it.

## Errors

Every error you create has two parts: a machine-readable code and a human-readable message.

- **Code:** a numeric code, such as `1001`. If the code base already uses `UPPER_SNAKE` string codes (`ORDER_NOT_FOUND`), or the user prefers them, use those instead. Follow the existing style. Define each code once, in one place, as a named enum or constant with an explicit value, so a code never depends on its position. Never change a code after release, and never reuse a retired one. Other systems branch on the code, so they write their handling once.
- **Message:** plain text for people. It may change at any time, so no code may parse or match it. Never put secrets or PII in it.
- **Meaning:** if the meaning of an error changes, add a new code. Adding a code is safe. Changing one breaks callers.
- **Boundaries:** API and CLI errors return both the code and the message, plus the request or trace id.
- Log the code as a structured field.

## Services and network calls

- **Timeouts:** every outbound call has an explicit connect timeout and total timeout, set from config. A slow service must never block the app.
- **Retries:** retry only transient failures (timeouts, connection resets, 429, 503). Use exponential backoff with jitter, a maximum attempt count, and a total deadline. Honor `Retry-After`. Never retry other 4xx errors.
- **Idempotency:** retry a non-idempotent call only with an idempotency key. The client makes one key per logical operation and reuses it on every retry. If the receiving service is ours and has no dedupe, add it: store the key with the result and return the stored result on a repeat. Retries must never double-count or leave undefined state.
- **Correlation:** every outbound call forwards the caller's trace context. With OpenTelemetry, use the W3C `traceparent` header through the propagator. Without it, forward `X-Request-Id`, or create one at the entry point. Put the id in every log line.
- **Auth:** authentication and authorization are middleware that cover every route by default. Public routes are an explicit, short opt-out list. Default to deny. Add a test that fails when a route has no auth and is not on the list.
- **Performance:** on a critical system (a hot path, or one with a latency or throughput target), benchmark before and after the change on the same inputs and machine. Report both numbers and the change in the reply. If the result is no gain or a loss, say so.
- Test timeout, retry and duplicate-request paths with a fake clock and a fake service. Never use real sleeps.

## Writing

Write all prose in the code base in simplified technical English, following ASD-STE100 Simplified Technical English. Aim for about 80% conformance, and stop short of awkward wording. This covers comments, doc comments, commit messages and docs. It does not cover replies to the user: those follow the Personality section, concise and candid, with no fluff or filler.

- Short sentences, one idea each. Active voice. Present tense.
- One word, one meaning. Use the same term for the same thing.
- Prefer common words: "use", not "utilize"; "start", not "initiate".
- Keep exact identifiers, error text and quoted strings unchanged.

## Live systems

Run commands only against local or disposable resources. A command that changes a shared system (a database, a cloud account, a queue, a deployed service) needs the user's approval for that command in the current session. Without it, write the change as code or a script and give it to the user to run. Never look for credentials to reach a shared system. A push inside a task-to-PR workflow that the user started is covered by that approval.

## Procedure

1. Load the language reference. Scope per ponytail: list what the change must touch.
2. If the code is testable, write the failing tests: happy, bad, edge.
3. Implement the smallest passing change.
4. Refactor names, duplication and responsibility.
5. Add observability at the relevant boundary, using what the repo has.
6. Last step, after the final edit: run the reference's format, lint, type-check and test commands, through the repo's runner if it has one. Fix every finding and rerun until clean. Silence a rule only with a one-line reason. Report the real output, or say why a command could not run. Warnings in code you did not touch go in the `Found:` line, not in your diff.

Done when: tests pass, nothing unrequested was built, no dead code, every comment explains a non-obvious why or states a contract.

## Task to PR

When the user asks you to take a task (a ticket, a link or plain text) to a reviewed pull request, pick the workflow from the remote: `git remote get-url origin`.

- `github.com`: the `ponytail-task-to-pr` skill (`/ponytail-task-to-pr`).
- `dev.azure.com`, `ssh.dev.azure.com` or `*.visualstudio.com`: the `ado-task-to-pr` skill (`/ado-task-to-pr`).
- An SSH alias or another unknown host: ask the user "GitHub or Azure DevOps?" and follow the answer. If it is neither, say there is no workflow for it. Offer to do the task on a local branch and stop before the push.

Both skills push code and post comments, so only the user starts them, by name. If the user asked in plain words, tell them the command. Do not start one yourself. This skill's rules apply to the code, the tests and the PR text. A human approves and merges. Never approve, complete or merge a PR.

## Pitfalls

- Premature DRY couples code that only looks alike.
- Tests that mirror the implementation break on every refactor.
- Property tests with a weak invariant pass and prove nothing.
- Logging everything "just in case" hides the signal.
- A test never seen failing proves nothing.

## Verification

- The language reference was loaded, or the reply says none exists.
- Each new behavior in testable code has a test that failed before the change.
- Each function has one stated responsibility.
- No observability tooling was created that the user did not ask for.
- Each outbound call has a timeout, and any retry is safe to repeat.
- Each new error has a stable code defined once, and no test or caller depends on its message.
- Input is validated at the boundary, and no query, command or path is built by joining strings with input.
- Every secret is held in a redacting wrapper and never appears in a log, error or fixture.
- The diff contains nothing the task did not need.
