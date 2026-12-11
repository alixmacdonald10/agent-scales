# AGENTS.md

Rules for agents that work in this repo. It holds personal skills, one folder per skill.

## Layout

```
skills/<skill-name>/SKILL.md
skills/<skill-name>/references/<file>.md   (optional)
```

The folder name equals the `name` in the frontmatter. Put long or optional material in `references/`.

## Actions

### Add a skill
1. Run `skills init <skill-name>` inside `skills/`.
2. Fill in the frontmatter: `name`, `description`, `version` (start at `0.1.0`), `author: amac`, `license`, `platforms`.
3. Write the body. Include When to Use, the rules or procedure, Pitfalls and Verification.
4. Add a row to the skills table in `README.md`, with a short explainer.

### Change a skill
1. Edit `SKILL.md` in this repo. Never edit the installed copy in `~/.agents/skills`. `skills update` overwrites it.
2. Bump `version`: patch for wording, minor for new or changed rules. A push to `main` with a new version makes the `tag` workflow create the tag `<skill-name>/v<version>`, with `git-cliff` release notes from the conventional commits that touched that skill. Each skill is tagged on its own. Without a bump, no tag is made. Use conventional commit messages (`feat:`, `fix:`, `chore:`) so the notes are not empty.
3. Update the `README.md` explainer if the behavior changed.

### Add a language to engineering-principles
1. Write `skills/engineering-principles/references/<language>.md` with these sections: allowed dependencies, tests, observability, style, lint and format commands, pitfalls. Keep it between 30 and 80 lines.
2. Put tools, commands and idioms in the reference. Put any rule that applies to every language in `SKILL.md`. Never repeat a general rule in a reference.
3. Add its marker files to the table in the "Language rules" section of `SKILL.md`.
4. Bump the minor version and update the language list in `README.md`.

### Remove a skill
1. Delete the folder and its row in `README.md`.
2. Run `skills remove <skill-name>` to clear the installed copy.

### Install or update
- Install: `skills add alixmacdonald10/agent-scales`. The repo is public, so no login is needed. Use the SSH URL `git@github.com:alixmacdonald10/agent-scales.git` only if the shorthand fails.
- Update: `skills update`
- Check: `skills list`

## Rules

- Keep the `description` under 60 characters, one sentence, ending with a period. Quote it if it contains a colon.
- Never put secrets, tokens, credentials or PII in a skill.
- Use repo-relative paths. No machine-local paths such as `/Users/...`.
- Every `related_skills` entry must name a skill that exists.
- Keep skills short. About 100 lines for a simple skill, 200 at most. Cut any line that does not change agent behavior.
- Do not commit or push. I do that myself.

## Writing

All prose in this repo goes through the `/no-ai-slop` skill before it is saved. This covers every `.md` file. Write in simplified technical English (ASD-STE100) at about 80% conformance. Keep code, commands and exact identifiers unchanged.
