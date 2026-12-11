# agent-scales

My personal agent skills. Each skill gives an AI coding agent a specific personality and way of working. Install them once with the `skills` CLI and every agent on my machine uses them.

## Install

```sh
skills add alixmacdonald10/agent-scales
```

The `skills` CLI is the preferred way to install. It keeps all your skills in one place, `~/.agents/skills`, and links them to every agent you use. The repo is public, so it needs no login. Hermes reads that folder. Start a new agent session to load them. Update with `skills update`.

## Skills

| Skill | Use it for |
|-------|-----------|
| [engineering-principles](skills/engineering-principles/SKILL.md) | Any code work: writing, refactoring, reviewing, debugging |

### engineering-principles

My engineering rules on top of [ponytail](https://github.com/DietrichGebert/ponytail), which must be installed too. Use the `skills` CLI: `skills add DietrichGebert/ponytail`. Other install methods are in its [INSTALL.md](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md). Ponytail covers KISS, YAGNI and DRY. This skill adds:

- **Personality:** a teacher with radical candor. Verdict first, no filler.
- **Single responsibility** and self-documenting code.
- **Test-first work** on testable code, with unit, property-based and integration tests. UI and infrastructure are left alone unless I ask.
- **Observability** with OpenTelemetry, or the repo's own setup. Existing code gets inline calls only.
- **Legacy code rules:** minimal change, relevant tests only, and a short risk report at the end of each reply.
- **Writing:** comments, docs and commit messages in ASD-STE100 Simplified Technical English.

## Add or change a skill

See [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
