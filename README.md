# AI-Skills

Skills for [Claude Code](https://claude.com/claude-code), published as a plugin
marketplace.

## Skills

| Skill | What it does |
|---|---|
| [humanize](plugins/ai-skills/skills/humanize) | Writes prose that does not read as machine-generated. Strips the tells listed on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). |

## Install

In Claude Code:

```
/plugin marketplace add MythologicalFalcon/AI-Skills
/plugin install ai-skills@falcon-skills
/reload-plugins
```

Plugin skills are namespaced by plugin name, so `humanize` is invoked as
`/ai-skills:humanize`. It also fires on its own when the description matches
what you are doing.

Later, pull new skills with:

```
/plugin marketplace update falcon-skills
```

Plugin versions are not pinned, so every commit here counts as a new version
and updates flow through on refresh.

### Without the marketplace

Symlink a single skill into `~/.claude/skills/` if you want it outside the
plugin system.

```bash
git clone git@github.com:MythologicalFalcon/AI-Skills.git
ln -s "$PWD/AI-Skills/plugins/ai-skills/skills/humanize" ~/.claude/skills/humanize
```

Windows, in an elevated PowerShell or with Developer Mode on:

```powershell
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\humanize" -Target "$PWD\AI-Skills\plugins\ai-skills\skills\humanize"
```

Do not do both for the same skill. You end up with two copies loaded under
different names.

## Layout

```
.claude-plugin/marketplace.json     catalog, one entry per plugin
plugins/ai-skills/
  .claude-plugin/plugin.json        plugin manifest
  skills/
    humanize/SKILL.md
```

## Adding a skill

Drop a directory into `plugins/ai-skills/skills/`, then commit. Nothing else
needs editing, because plugins discover `skills/<name>/SKILL.md` by convention.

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

Check the manifests before pushing:

```
claude plugin validate .
```
