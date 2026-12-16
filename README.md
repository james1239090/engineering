# Engineering

Engineering principles and skills for coding agents that work across projects.

## [Ship-it](skills/ship-it/SKILL.md)

Solve the real problem with the least complexity it needs, prove the result at a cost that matches the risk, and keep a way to recover from mistakes.

Ten principles cover clarifying requirements, investigating root causes, weighing design trade-offs, verification and delivery. Apply them according to the risk of the task. A project's own required checks still apply.

### Install

Clone the repo, then link the skill into your personal skills directory from the repo root. If you already have a skill with the same name, use the full path method below instead.

```sh
git clone https://github.com/james1239090/engineering.git
cd engineering
```

Claude Code:

```sh
mkdir -p "$HOME/.claude/skills"
ln -s "$PWD/skills/ship-it" "$HOME/.claude/skills/ship-it"
```

Codex:

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/ship-it" "$HOME/.agents/skills/ship-it"
```

### Use

Start a new session and call the skill with `/ship-it` in Claude Code or `$ship-it` in Codex. For example:

> $ship-it Fix the export that drops rows. Reproduce it first, then verify the fix, and stop once local tests pass.

If another plugin provides a skill with the same name, point to the file directly:

> Follow the Ship-it principles in /path/to/engineering/skills/ship-it/SKILL.md to finish this feature.

## Licence

[MIT](LICENSE)
