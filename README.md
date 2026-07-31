# AI

Skills for [Claude Code](https://claude.com/claude-code), published as a plugin
marketplace.

## Skills

| Skill | What it does |
|---|---|
| [humanize](plugins/ai/skills/humanize) | Writes prose that does not read as machine-generated. Strips the tells listed on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). |

## Install

In Claude Code:

```
/plugin marketplace add MythologicalFalcon/AI
/plugin install ai@falcon-skills
/reload-plugins
```

Plugin skills are namespaced by plugin name, so `humanize` is invoked as
`/ai:humanize`. It also fires on its own when the description matches what you
are doing.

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
git clone git@github.com:MythologicalFalcon/AI.git
ln -s "$PWD/AI/plugins/ai/skills/humanize" ~/.claude/skills/humanize
```

Windows, in an elevated PowerShell or with Developer Mode on:

```powershell
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\humanize" -Target "$PWD\AI\plugins\ai\skills\humanize"
```

Do not do both for the same skill. You end up with two copies loaded under
different names.

## Layout

```
.claude-plugin/marketplace.json     catalog, one entry per plugin
plugins/ai/
  .claude-plugin/plugin.json        plugin manifest
  skills/
    humanize/SKILL.md
```

## Adding a skill

Drop a directory into `plugins/ai/skills/`, then commit. Nothing else needs
editing, because plugins discover `skills/<name>/SKILL.md` by convention.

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

The directory name is the invocation name. `skills/humanize/` becomes
`/ai:humanize`. Keep the frontmatter `name` identical to the directory to avoid
confusion, and use no spaces or path separators.

Skills from different plugins never collide, because the plugin name is the
namespace. Two skills inside this plugin do collide, so keep directory names
distinct.

### Quote the description

Wrap `description` in single quotes. An unquoted YAML scalar breaks on a colon
followed by a space, and a broken frontmatter block does not stop the skill from
loading. It loads with every field silently dropped, which means an empty
description, which means the skill never fires on its own.

```yaml
description: 'Use for X, including A, B, and C. Also when the user says "foo".'
```

Single quotes let you keep double quotes and colons inside the text. Double an
apostrophe if you need one.

### Validate before pushing

```
claude plugin validate .            # manifests only
claude plugin validate ./plugins/ai # manifests AND skill frontmatter
```

The first command passes even when a skill is broken. Run the second one.

## Renaming

If a plugin is renamed, add the old name to `renames` in `marketplace.json` so
installed copies migrate instead of breaking:

```json
"renames": { "old-name": "new-name" }
```

Map to `null` instead of a string when a plugin is removed outright.
