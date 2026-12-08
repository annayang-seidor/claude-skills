# claude-skills

Personal [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills).

| Skill | What it does |
| --- | --- |
| [`readable-ai-dev`](skills/readable-ai-dev/SKILL.md) | How to write code comments, ADRs, PR descriptions, PR and review comments, and commit messages: short, plain, no HTML, only what the code doesn't say. |

## Install

Link a skill into your global skills folder:

```sh
git clone git@github.com:annayang-seidor/claude-skills.git ~/o/claude-skills
ln -s ~/o/claude-skills/skills/readable-ai-dev ~/.claude/skills/readable-ai-dev
```

Claude Code picks it up in the next session.
