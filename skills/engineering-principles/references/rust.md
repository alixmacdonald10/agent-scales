# Rust

Tools and idioms only. General rules live in `SKILL.md`.

Dependencies you may add: `rstest` and `criterion` (both under `[dev-dependencies]`) and, for a plain CLI binary, `log` with `fern`.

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

## Benchmarks
- Use `criterion`, with files in `benches/` and `harness = false` on each `[[bench]]` entry in `Cargo.toml`. Run `cargo bench`.
- Run it before the change and after, and report criterion's change figures.

## Observability
- Services and libraries: `tracing`, with `#[instrument(skip(secret_arg))]` on boundary functions and `info!`, `warn!` or `error!` with structured fields. OpenTelemetry connects through `tracing-opentelemetry`.
- If the repo uses the `log` crate, use that.
- Plain CLI binary with no logging: `log` with `fern`, set up in `main`, chained to `std::io::stderr()`. Never chain stdout.

## Style
- No `unwrap()` or `expect()` in non-test code. Use `?`. Use `expect("reason")` only for a provable invariant, and state it.
- `thiserror` for library error types and `anyhow` for binaries, if the repo has them.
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
