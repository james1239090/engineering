# Engineering

Engineering principles and skills for coding agents that work across projects.

## Skills

| Skill | Use it to |
| --- | --- |
| [Ship-it](skills/ship-it/SKILL.md) | Take a change from brief to confirmed delivery with the least complexity it needs |
| [Verify UI](skills/verify-ui/SKILL.md) | Prove a visible change in the real app, with claims first and a before/after pair |
| [Ticket automation](skills/ticket-automation/SKILL.md) | Turn monitoring signals into checkable tickets, hand them over and measure the result |
| [Review automation](skills/review-automation/SKILL.md) | Build an unattended pull request reviewer whose approval can be relied on and whose comments are worth reading |

Each skill is a short set of principles. Apply them according to the risk of the task. A project's own required checks still apply, and the skills bring no scripts: they work with the tools the project already has.

## Install

Clone the repo, then link the skills you want into your personal skills directory from the repo root. If you already have a skill with the same name, leave it out and use the full path method below instead.

```sh
git clone https://github.com/james1239090/engineering.git
cd engineering
```

Claude Code:

```sh
mkdir -p "$HOME/.claude/skills"
for skill in ship-it verify-ui ticket-automation review-automation; do
  ln -s "$PWD/skills/$skill" "$HOME/.claude/skills/$skill"
done
```

Codex:

```sh
mkdir -p "$HOME/.agents/skills"
for skill in ship-it verify-ui ticket-automation review-automation; do
  ln -s "$PWD/skills/$skill" "$HOME/.agents/skills/$skill"
done
```

## Use

Start a new session and call a skill by name, such as `/ship-it` in Claude Code or `$ship-it` in Codex. For example:

> $ship-it Fix the export that drops rows. Reproduce it first, then verify the fix, and stop once local tests pass.

> $verify-ui Prove that the saved address appears without a reload, and show the old behaviour.

> $ticket-automation Write the filing rules for a job that turns new production errors into Linear tickets.

> $review-automation Design agent review for this repository: the workflow, the review skill and the approval rules. Start in dry run.

If another plugin provides a skill with the same name, point to the file directly:

> Follow the Ship-it principles in /path/to/engineering/skills/ship-it/SKILL.md to finish this feature.

## Licence

[MIT](LICENSE)
