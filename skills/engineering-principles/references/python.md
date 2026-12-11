# Python

Tools and idioms only. General rules live in `SKILL.md`.

Dependencies you may add: `pydantic`, and `pytest-benchmark` as a dev dependency.

## Environment
- Use `uv` by default, with a project virtual environment in `.venv`. Create a project with `uv init`. Add dependencies with `uv add` (`uv add --dev` for dev tools). Install with `uv sync`. Run everything with `uv run`.
- Never `pip install` into the global or system Python. Never create a second environment by hand.
- Commit `uv.lock`.
- If the repo uses another tool (poetry, pip with `requirements.txt`), use that tool and its environment. Do not migrate it unless asked.

## pyproject.toml
Run ruff with every rule on. The two ignores clash with the formatter. The Google convention settles the conflicting docstring rules:

```toml
[tool.ruff.lint]
select = ["ALL"]
ignore = ["COM812", "ISC001"]

[tool.ruff.lint.pydocstyle]
convention = "google"

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101", "PLR2004", "D"]
```

New projects get this table. In an existing project, add it only if there is no ruff config, and tell the user: `ALL` can raise many new warnings. Pin the ruff version, because each release can add rules to `ALL`.

## Tests
- `pytest`, with `@pytest.mark.parametrize` for cases.
- `pytest.raises` for errors. For pydantic models, expect `ValidationError`.
- `hypothesis` for property-based tests.
- Integration: in-memory SQLite, `tmp_path`, or `testcontainers` if the repo has it.
- Async: the repo's plugin (`pytest-asyncio` or `anyio`).

## Untrusted input
- SQL: placeholders with the driver's parameters, for example `cursor.execute("... WHERE id = ?", (item_id,))`. No f-strings or `%` in SQL text. With SQLAlchemy, use bound parameters, not `text()` with joined strings.
- Processes: `subprocess.run([...], shell=False)` with an argument list. Never `shell=True` or `os.system` with input.
- Paths: `(base / name).resolve()`, then check `is_relative_to(base.resolve())`.
- HTML: use the template engine's auto-escaping, or `html.escape`. Never `eval`, `exec` or `pickle.loads` on input.
- Validate with `pydantic` at the boundary. Ruff's `S` rules (`S608` SQL strings, `S602` and `S604` shell, `S301` pickle) catch many of these.

## Secrets
- Use `pydantic.SecretStr` (or `SecretBytes`) for every secret field. Its `repr`, `str` and JSON output show `**********`.
- Read the value only at the point of use, with `.get_secret_value()`. Do not store the result.
- Load settings through `pydantic-settings` if the repo has it, so secrets arrive as `SecretStr` from the environment.
- Use `getpass` or the environment for interactive secrets. Never pass a secret as a command-line argument, because other users can see it in the process list.

## Error codes
- One `ErrorCode` class that extends `enum.IntEnum`, with explicit values, for example `ORDER_NOT_FOUND = 1001`. Never renumber it.
- A base exception with a `code` attribute and a `message`. Subclass it for each error. Return `code` and `message` in API responses, for example as fields of a pydantic model.
- If the repo uses string codes, use `enum.StrEnum` with the `UPPER_SNAKE` values.

## Benchmarks
- Use `pytest-benchmark`: a test that takes the `benchmark` fixture. Keep these tests in a `benchmarks/` folder, so the normal test run stays fast.
- Before the change: `pytest benchmarks --benchmark-save=before`. After: `pytest benchmarks --benchmark-compare=<id of the saved run>`. Report the compared figures.

## Observability
- `logging.getLogger(__name__)`. Pass context with `extra=`. No f-strings in log calls: `log.info("saved %s", order_id)`.
- Traces: `opentelemetry-api` only. `trace.get_tracer(__name__)` and a span at each boundary.

## Style
- Type hints on every public function. `ty` is the type checker, unless the repo uses `mypy` or `pyright`.
- Raise specific exceptions, never a bare `except`. Keep the cause with `raise NewError(...) from err`.
- No `assert` for input checks. Python removes it under `-O`.
- Prefer `pydantic` v2 at trust boundaries: `BaseModel`, `Model.model_validate(data)`, `ConfigDict(frozen=True)`, strict types where coercion hides bugs. Use plain `dataclasses` for trusted data inside.
- Prefer `pathlib` and the standard library.
- Docstring: one line. Match the repo's style.

## Lint and format commands
Run each through `uv run`, or the repo's own runner if it does not use uv:

1. `uv run ruff format`
2. `uv run ruff check --fix`
3. `uv run ty check`
4. `uv audit --locked` (mandatory, every run)
5. `uv run pytest`

`uv audit` checks `uv.lock` against the OSV vulnerability database. Fix a finding by upgrading the package, for example `uv lock --upgrade-package <name>`. Never add an `--ignore` without the user's approval, and state the advisory id in the reply. In a repo that does not use uv, run `pip-audit` instead. If the audit tool is missing, do not skip the step and do not install it yourself. Tell the user.

## Pitfalls
- Mutable default arguments.
- Naive `datetime` values. Use time zone aware ones.
