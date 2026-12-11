# Rust

Tools and idioms only. General rules live in `SKILL.md`.

Dependencies you may add: `thiserror`, `secrecy`, `rstest` and `criterion` (the last two under `[dev-dependencies]`) and, for a plain CLI binary, `log` with `fern`.

## Cargo.toml
Set Clippy pedantic in the manifest. The low priority lets single `allow` lines override it:

```toml
[lints.clippy]
pedantic = { level = "warn", priority = -1 }
```

In a workspace, use `[workspace.lints.clippy]` and add `[lints] workspace = true` to each member crate. New crates get this table. In an existing crate, add it only if absent, and tell the user: pedantic can raise many new warnings.

## Tests
- Unit: `#[cfg(test)] mod tests` in the same file. Integration: files in `tests/`, public API only.
- `rstest` for cases: one function with `#[case(...)]` rows, `#[fixture]` for shared setup.
- `proptest` for property-based tests.
- Match the error variant, not the message text.
- Doc tests (`///` examples) count as tests. Keep them correct.

## Untrusted input
- SQL: bind parameters, for example `sqlx::query("... WHERE id = $1").bind(id)`, or the repo's query builder. Never `format!` input into SQL.
- Processes: `std::process::Command::new(program).arg(arg)`. Never `sh -c` with input.
- Paths: `canonicalize()` the result, then check `starts_with(base)`.
- Parse into typed structs with `serde`. Add `#[serde(deny_unknown_fields)]` on request types.
- Parse once at the boundary into types that cannot hold invalid values. Do not pass raw `String` inward.

## Secrets
- Wrap every secret in `secrecy::SecretBox<T>`. For text use `SecretString`. Their `Debug` output is redacted.
- Read the value only at the point of use, with `.expose_secret()`. Do not store the result.
- Build the secret at the boundary: deserialize config into `SecretString`, or call `SecretString::from(value)`. Do not derive `Serialize` for a type that holds one.
- `secrecy` clears the memory when the value drops. That only helps if you do not copy the value out.

## Error codes
- One `ErrorCode` enum with explicit discriminants, for example `#[repr(u32)] enum ErrorCode { OrderNotFound = 1001 }`. Never reorder or renumber it.
- Each error type has `fn code(&self) -> ErrorCode`. Match on the code, not on the `Display` text.
- If the repo uses string codes, use an enum with an `as_str()` method that returns the `UPPER_SNAKE` value.

## Benchmarks
- Use `criterion`, with files in `benches/` and `harness = false` on each `[[bench]]` entry in `Cargo.toml`. Run `cargo bench`.
- Run it before the change and after, and report criterion's change figures.

## Observability
- Services and libraries: `tracing`, with `#[instrument(skip(secret_arg))]` on boundary functions and `info!`, `warn!` or `error!` with structured fields. OpenTelemetry connects through `tracing-opentelemetry`.
- If the repo uses the `log` crate, use that.
- Plain CLI binary with no logging: `log` with `fern`, set up in `main`, chained to `std::io::stderr()`. Never chain stdout.

## Style
- No `unwrap()` or `expect()` in non-test code. Use `?`. Use `expect("reason")` only for a provable invariant, and state it.
- Prefer `thiserror` for every custom error type: `#[derive(Error)]`, `#[error("...")]` for the message, and `#[from]` or `#[source]` to keep the cause. Do not hand-write `Display` and `Error` impls.
- `anyhow` is for top-level binary glue only, where no caller needs to match the error. Never return it from a library or from code that has an `ErrorCode`.
- Fix ownership. Do not `clone()` to quiet the borrow checker.
- Doc comments: `///`, one line. Add `# Errors` and `# Panics` sections where they apply.

## Lint and format commands
1. `cargo fmt`
2. `cargo clippy --all-targets --all-features -- -D warnings`
3. `cargo audit` (mandatory, every run)
4. `cargo test`

`cargo audit` checks `Cargo.lock` against the RustSec advisory database. Fix a finding by updating the affected crate, for example `cargo update -p <crate>`. Never add an ignore entry without the user's approval, and state the advisory id in the reply. Report unmaintained and yanked warnings too. If `cargo-audit` is not installed, do not skip it and do not install it yourself. Tell the user to run `cargo install cargo-audit`.

## Pitfalls
- A lock held across an `.await`.
- `Box<dyn Trait>` where a concrete type or an enum is enough.
