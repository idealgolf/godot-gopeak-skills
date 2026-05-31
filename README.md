# godot-gopeak-skills

Claude Code skill pack for **Godot 4.x** game development, adapted for the
[GoPeak MCP server](https://github.com/HaD0Yun/Gopeak-godot-mcp).

Provides four composable skills that Claude Code auto-activates when relevant:
GDScript code generation, scene design, shader authoring, and an interactive
workflow that uses GoPeak's `mcp__godot__*` toolset.

## Why this exists

The upstream project
[`alexmeckes/godot-claude-skills`](https://github.com/alexmeckes/godot-claude-skills)
contains excellent Godot knowledge but has two problems:

1. **4 of 5 SKILL.md files lack YAML frontmatter**, so Claude Code does not
   index them. Only `godot-interactive` loads.
2. **`godot-interactive` is hard-coded to a different MCP server**
   (Coding-Solo's `godot-mcp`, which exposes `godot_connect`,
   `godot_editor_get_scene_tree`, `godot_runtime_*`, etc.). It is incompatible
   with **GoPeak**, which uses the `mcp__godot__editor-status`,
   `mcp__godot__scene-nodes` namespace.

This project:

- Re-publishes the upstream's engine-agnostic knowledge (GDScript, TSCN,
  shaders) **with proper frontmatter** so all skills load.
- Adds a **new `godot-workflow` skill** with GoPeak-native tool references and
  discovery patterns via `mcp__godot__tool-catalog`.

## Prerequisites

- Claude Code with plugin support
- Godot Engine 4.x (tested with 4.6.3)
- [GoPeak MCP server](https://github.com/HaD0Yun/Gopeak-godot-mcp) installed
  and connected (`mcp__godot__editor-status` returns `connected: true`)
- The three GoPeak addons enabled in your Godot project:
  `godot_mcp_editor`, `godot_mcp_runtime`, `auto_reload`

## Installation

### From GitHub (recommended)

```bash
claude plugin marketplace add idealgolf/godot-gopeak-skills
claude plugin install godot-gopeak-skills
```

Then in any Claude Code session, run `/reload-skills`.

### From a local clone

```bash
git clone https://github.com/idealgolf/godot-gopeak-skills.git ~/Projects/godot-gopeak-skills
claude plugin marketplace add ~/Projects/godot-gopeak-skills
claude plugin install godot-gopeak-skills
```

## Skills included

| Skill | Triggers on | What it covers |
|---|---|---|
| `godot-code-gen` | Writing/editing `.gd` files; GDScript questions | Type hints, `@export`/`@onready`/`@tool`, signals, state machines, `CharacterBody2D`/`3D` movement, resources, autoloads, async/await, tweens, scene instantiation, input handling |
| `godot-scene-design` | Creating/editing `.tscn` files; node hierarchy design | TSCN text format, ext/sub resources, node hierarchy templates (player, enemy, UI, HUD, level, dialogue), collision layers, groups, instancing, animation setup |
| `godot-shader` | Writing/editing `.gdshader` files | All `shader_type` variants, uniforms + hints, 2D effects (flash, outline, dissolve, pixelate, wave, gradient, chromatic aberration), 3D (PBR, fresnel, triplanar, hologram), post-processing (vignette, CRT), particles |
| `godot-workflow` | Interactive Godot tasks via GoPeak MCP | When to choose file vs live-editor vs runtime tools, full `mcp__godot__*` tool map, discovery of dynamic GoPeak tool groups, inspect-before-edit discipline, common recipes |

## Updating

```bash
claude plugin update godot-gopeak-skills
```

For local installs, just `git pull` in the repo directory — Claude Code picks
up changes on next `/reload-skills`.

## Optional add-ons

These are not required, but pair well with this pack:

### Full-text docs search (recommended for serious work)

[`james2doyle/godot-docs-mcp`](https://github.com/james2doyle/godot-docs-mcp) — a
hosted MCP server that exposes Godot docs through full-text search. Supports
multi-version queries (`stable`, `4.6`, `4.5`, `4.4`, `4.3`). MIT-licensed,
zero install on your side — just register the remote endpoint:

```bash
claude mcp add godot-docs --transport http https://godot-docs-mcp.j2d.workers.dev/mcp
```

Once registered, the skills will reach for `search_docs` when ClassDB doesn't
have the answer (this is documented in the "Docs lookup policy" section of
each skill).

### Live introspection (already required)

This pack assumes you have [`GoPeak`](https://github.com/HaD0Yun/Gopeak-godot-mcp)
installed and the editor bridge connected. ClassDB introspection
(`mcp__godot__class-info`, `class-query`) is the primary line of defence
against API drift — see Prerequisites above.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the conventions used (YAML
frontmatter, tool-name namespace, semver) and instructions for adding new
skills or porting knowledge from other skill packs.

## Credits

- **GDScript / scene-design / shader content**: adapted from
  [`alexmeckes/godot-claude-skills`](https://github.com/alexmeckes/godot-claude-skills)
  (MIT). Categories A (engine-agnostic knowledge) of the upstream were
  preserved verbatim; tool-coupled and outdated content was rewritten.
- **GoPeak MCP server**: [`HaD0Yun/Gopeak-godot-mcp`](https://github.com/HaD0Yun/Gopeak-godot-mcp).
- **Methodology framework**: [`obra/superpowers`](https://github.com/obra/superpowers).

## License

MIT — see [LICENSE](./LICENSE). Upstream attribution preserved per its MIT
terms.
