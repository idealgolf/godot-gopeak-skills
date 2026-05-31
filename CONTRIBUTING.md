# Contributing to godot-gopeak-skills

This document covers how the skill pack is structured, how to add or modify
skills, and how to release new versions.

## File structure

```
godot-gopeak-skills/
├── .claude-plugin/
│   ├── marketplace.json  ← lists the plugin(s) this marketplace publishes
│   └── plugin.json       ← metadata for this plugin
├── skills/
│   └── <skill-name>/
│       └── SKILL.md      ← the skill itself (YAML frontmatter + body)
├── README.md
├── CONTRIBUTING.md       (this file)
├── CHANGELOG.md
└── LICENSE
```

Each subdirectory under `skills/` is one Claude Code skill. Claude Code
discovers them by reading `plugin.json`'s `skills: "./skills/"` entry and
walking the directory tree.

## SKILL.md format

Every `SKILL.md` **must** start with YAML frontmatter, followed by the body:

```markdown
---
name: <kebab-case-skill-id>
description: <one or two sentences describing when this skill should activate>
---

# Skill Body

Markdown content describing knowledge, patterns, conventions, and recipes the
model should follow when the skill is active.
```

Without the frontmatter, Claude Code will **not load the skill** — this was
the bug we fixed in our adaptation of the upstream pack.

### Writing good `description` lines

The `description` is what Claude Code uses to decide when to auto-activate
a skill. Make it concrete:

- ✅ "Use when writing or editing GDScript (.gd) files in Godot 4.x projects.
  Covers type hints, @export annotations, signals, state machines, CharacterBody
  movement, async/await, tweens."
- ❌ "Helps with Godot programming."

Include both the **trigger conditions** (file types, task descriptions) and a
short **inventory of the content** so the matcher has something to grip on.

## Tool-name conventions

Inside skill bodies, when you reference tools, use the **actual tool names**
that Claude Code will see:

| Surface | Naming convention | Examples |
|---|---|---|
| GoPeak MCP | `mcp__godot__<name>` | `mcp__godot__editor-status`, `mcp__godot__scene-nodes` |
| Claude Code built-ins | bare name | `Read`, `Write`, `Edit`, `Bash`, `Grep` |
| Superpowers skills | `superpowers:<skill>` | `superpowers:brainstorming` |
| MCP discovery | `mcp__godot__tool-catalog` | (used to pull more tools on demand) |

**Do not** reference tool names from other MCP servers (e.g., Coding-Solo's
`godot-mcp` which uses `godot_connect`, `godot_editor_*`, `godot_runtime_*`).
Those names will not resolve and will make the skill misleading.

## Adding a new skill

1. **Create the directory**:
   ```bash
   mkdir skills/<new-skill-name>
   ```

2. **Write `skills/<new-skill-name>/SKILL.md`** with valid frontmatter (see
   format above).

3. **Update `CHANGELOG.md`** under `[Unreleased]`:
   ```markdown
   ### Added
   - `<new-skill-name>` — short summary
   ```

4. **Bump the version** in both `.claude-plugin/plugin.json` and
   `.claude-plugin/marketplace.json` (see Versioning below). Move the
   `[Unreleased]` entry to a new dated version in CHANGELOG.

5. **Commit**:
   ```bash
   git add -A
   git commit -m "feat(<new-skill-name>): describe what it covers"
   ```

6. **Tag and push**:
   ```bash
   git tag v<new-version>
   git push origin main --tags
   ```

7. **Locally test** before release:
   ```bash
   claude plugin update godot-gopeak-skills   # if installed from GitHub
   # or, for local marketplace installs, the change is live after /reload-skills
   ```

## Updating an existing skill

1. Edit the relevant `skills/*/SKILL.md`.
2. Bump version (patch for content tweaks, minor for new capabilities, major
   for breaking changes — see Versioning).
3. Update `CHANGELOG.md` with `### Changed`, `### Fixed`, or `### Removed`
   sections.
4. Commit + tag + push as above.

## Versioning (semver)

Format: `MAJOR.MINOR.PATCH`.

- **PATCH** (1.0.0 → 1.0.1): typos, small content tweaks, clarifications.
- **MINOR** (1.0.1 → 1.1.0): new skill added, new section in existing skill,
  new recipe.
- **MAJOR** (1.x.y → 2.0.0): renaming a skill (breaks installations referencing
  the old name), removing a skill, changing the frontmatter contract.

Bump in three places:
- `.claude-plugin/plugin.json` → `version` field
- `.claude-plugin/marketplace.json` → `plugins[0].version` field
- `CHANGELOG.md` → new dated section

## Importing knowledge from other skill packs

Two approaches depending on how much you want to absorb:

### Manual extract (preferred for small lifts)

1. Read the source SKILL.md.
2. Identify what is engine-agnostic (Category A in our audit terminology)
   vs tool-coupled vs workflow methodology.
3. Copy the engine-agnostic content into a new or existing skill body.
4. **In the commit message**, cite the source and license:
   ```
   feat(godot-physics): adapt RigidBody patterns from <source>
   
   Source: https://github.com/foo/bar (MIT)
   Lift: section "RigidBody Tips" → skills/godot-physics/SKILL.md
   ```
5. **In LICENSE**, add an entry under the "Portions adapted from" section
   citing the new source.

### Git submodule (for tracking upstream)

If you want to follow an upstream and pick from it over time:

```bash
git submodule add https://github.com/foo/bar.git external/<source-name>
git submodule update --remote external/<source-name>
```

Then point to specific files when extracting. Submodule keeps the source code
visible without copying.

## Testing changes locally

After modifying any skill file:

1. In the Claude Code session: `/reload-skills`
2. Look at the system reminder that lists available skills — your skill
   should appear in the form `godot-gopeak-skills:<skill-name>`.
3. **Spot test the trigger**: send a message that should activate the skill
   (e.g., "I need a state machine for an enemy" should activate
   `godot-code-gen`). Watch for any reasoning that uses the skill's
   guidance.

If a skill is not appearing:
- Run `head -5 skills/<name>/SKILL.md` — the first 5 lines must be the YAML
  frontmatter block (`---`, `name:`, `description:`, `---`, blank line).
- Check `claude plugin list` to confirm `godot-gopeak-skills` is `enabled`.

## Style guide

- Markdown lists use `-` (not `*`).
- Code blocks always specify the language: `gdscript`, `glsl`, `ini`, `bash`,
  `json`, etc.
- File paths in prose use backticks: `skills/godot-code-gen/SKILL.md`.
- Tool names in prose use backticks: `mcp__godot__editor-status`.
- Keep skill bodies focused — each skill should have one clear responsibility.
  If a skill grows past ~15 KB, consider splitting.
