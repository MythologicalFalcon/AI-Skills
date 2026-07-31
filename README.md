# AI-Skills

Skills for [Claude Code](https://claude.com/claude-code). One directory per skill,
each holding a `SKILL.md` with YAML frontmatter that Claude reads to decide when
the skill applies.

## Skills

| Skill | What it does |
|---|---|
| [humanize](skills/humanize) | Writes prose that does not read as machine-generated. Strips the tells listed on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). |

## Install

Personal skills live in `~/.claude/skills/`. Project skills live in
`.claude/skills/` inside the repo. Both work the same way.

Clone once, then symlink the skills you want. Symlinks mean a `git pull` updates
them in place.

macOS and Linux:

```bash
git clone git@github.com:MythologicalFalcon/AI-Skills.git
ln -s "$PWD/AI-Skills/skills/humanize" ~/.claude/skills/humanize
```

Windows, in an elevated PowerShell or with Developer Mode on:

```powershell
git clone git@github.com:MythologicalFalcon/AI-Skills.git
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\humanize" -Target "$PWD\AI-Skills\skills\humanize"
```

If symlinks are awkward, copy the directory instead. You then re-copy after
each pull.

Restart Claude Code afterwards. Check it loaded with `/humanize`.

## Adding a skill

```
skills/
  your-skill/
    SKILL.md
```

`SKILL.md` needs frontmatter:

```yaml
---
name: your-skill
description: What it does, and the phrases that should trigger it.
version: 1.0.0
---
```

The `description` is the only thing Claude sees before loading the skill, so it
decides whether the skill ever fires. Write it for matching, not for humans. Name
the artifacts ("README", "commit message", "SQL migration") and the phrases a
user would actually type. Everything under the frontmatter loads only once the
skill is invoked, so length there costs nothing until it is needed.

Keep one skill to one job. A skill that covers three unrelated things fires at
the wrong times for two of them.
