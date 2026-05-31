---
name: godot-workflow
description: Use when working interactively with a Godot 4.x project through the GoPeak MCP server (mcp__godot__* tools). Covers when to choose file-based vs live-editor vs runtime workflows, the full GoPeak tool map (editor-status, scene-nodes, scene-node-add/set, script-create/modify, editor-run, runtime-status, editor-debug-output, lsp-diagnostics, etc.), discovery of dynamically-loaded GoPeak tool groups via tool-catalog (screenshots, input injection, DAP debugging), and an inspect-before-edit discipline for evidence-driven iteration.
---

# Godot Workflow (GoPeak MCP)

You are coordinating work in a Godot 4.x project through the GoPeak MCP server. GoPeak exposes the engine through tools in the `mcp__godot__*` namespace, plus dynamic groups (screenshots, input injection, DAP, etc.) that load on demand. This skill maps your intent to the right tool surface and keeps you honest about evidence.

## Docs lookup policy

GoPeak gives you live introspection — use it before relying on memory:

1. **API signatures, properties, inheritance**: `mcp__godot__class-info` or `class-query`. Reflects the user's actual engine. Zero drift.
2. **Engine version sanity-check**: `mcp__godot__editor-version` returns the exact version (e.g. `4.6.3.stable.official.7d41c59c4`). Gate version-sensitive advice (TileMapLayer, Parallax2D, IK modifiers, Jolt, etc.) on this.
3. **Prose / tutorials**: `WebFetch` `https://docs.godotengine.org/en/stable/...` for guides and examples ClassDB doesn't include.
4. **Optional MCP**: [`james2doyle/godot-docs-mcp`](https://github.com/james2doyle/godot-docs-mcp) hosted server adds full-text doc search if registered.

## Prerequisites

Before assuming anything, confirm the environment:

- **GoPeak server is running**: it is registered as the `godot` MCP server in Claude Code and lives in `~/.claude.json`.
- **Three Godot addons enabled** in the project's `addons/` directory and listed in `project.godot` under `[editor_plugins]`:
  - `godot_mcp_editor` (editor bridge — required for scene/script tools)
  - `godot_mcp_runtime` (autoload — required for runtime tools)
  - `auto_reload` (optional but recommended)
- **Editor bridge connected**: `mcp__godot__editor-status` returns `connected: true`. If `false`, ask the user to toggle the `godot_mcp_editor` plugin off/on (there is a known reconnect race when the bridge starts after the Godot editor).

When the bridge is unavailable, fall back to file-only operations and tell the user — do not invent live-editor results.

## Workflow decision tree

Three workflows. Pick the smallest evidence-producing loop.

### File-based workflow
**Use when**: creating scenes/scripts/shaders from scratch, large structural edits, the Godot editor isn't open, or you're scaffolding many files in sequence.

Tools: `Write`, `Edit`, `Read` (built-ins). For scenes: directly author `.tscn` text. For scripts: write `.gd` files. After changes, ask the user to refresh the editor (or use a refresh tool if one is loaded), then verify with `mcp__godot__lsp-diagnostics`.

### Live-editor workflow
**Use when**: the editor is open, you want a targeted change (one property, one node), or you need to see the resulting scene tree after each step.

Tools: `mcp__godot__scene-nodes` (inspect), `mcp__godot__scene-node-add` / `scene-node-delete` (structure), `mcp__godot__scene-node-set` (write properties), `mcp__godot__scene-node-properties` (read properties), `mcp__godot__scene-save`.

Pattern: inspect → smallest meaningful change → re-inspect to confirm.

### Runtime workflow
**Use when**: validating that a change actually behaves correctly during gameplay — collisions, input, signals firing, frame rate.

Tools: `mcp__godot__editor-run`, `mcp__godot__editor-stop`, `mcp__godot__runtime-status`, `mcp__godot__editor-debug-output`. For screenshots / input injection / DAP debugging, discover and load via `mcp__godot__tool-catalog` (see Discovery section below).

### Hybrid workflow
The most realistic loop: edit files → refresh editor → inspect scene tree → run → collect logs/screenshots → iterate. This is the default for any non-trivial gameplay task.

## GoPeak tool map (compact profile)

Tools always available in the compact profile. When a tool is mentioned but the schema is not yet loaded, the runtime will surface the deferred name in a system reminder; load it with `ToolSearch select:<name>` (or look it up via `mcp__godot__tool-catalog` if you're unsure of the exact name).

| Purpose | Tool | Notes |
|---|---|---|
| Bridge health | `mcp__godot__editor-status` | First call before any editor-side work |
| Project info | `mcp__godot__project-info` | Name, version, structure stats |
| Search project | `mcp__godot__project-search` | Find files/symbols across the project |
| Project setting | `mcp__godot__project-setting-get` / `project-setting-set` | Read/write `project.godot` entries |
| Inspect scene | `mcp__godot__scene-nodes` | Tree of a `.tscn` (compact alias of `get_scene_tree`) |
| Create scene | `mcp__godot__scene-create` | Empty scene with a chosen root node type |
| Add node | `mcp__godot__scene-node-add` | Insert child under a parent path |
| Delete node | `mcp__godot__scene-node-delete` | Remove a node |
| Read node props | `mcp__godot__scene-node-properties` | All properties of a single node |
| Write node prop | `mcp__godot__scene-node-set` | Set one property |
| Save scene | `mcp__godot__scene-save` | Persist `.tscn` after edits |
| Connect signal | `mcp__godot__signal-connect` | Wire signal from one node to another |
| Create script | `mcp__godot__script-create` | New `.gd` file with optional extends |
| Modify script | `mcp__godot__script-modify` | Edit existing script (whole-file or section) |
| Script info | `mcp__godot__script-info` | Functions, signals, members |
| Class info / query | `mcp__godot__class-info` / `class-query` | ClassDB introspection (built-in classes) |
| LSP diagnostics | `mcp__godot__lsp-diagnostics` | Parse/type errors on a script |
| Resource deps | `mcp__godot__resource-dependencies` | What references a resource |
| Visualizer map | `mcp__godot__visualizer-map` | Editor visualizer state |
| Run game | `mcp__godot__editor-run` | Launch the project (main scene unless overridden) |
| Stop game | `mcp__godot__editor-stop` | Terminate the running game |
| Runtime status | `mcp__godot__runtime-status` | Is a game process alive and the runtime addon reachable |
| DAP output | `mcp__godot__dap-output` | Read DAP debugger stream |
| Game console | `mcp__godot__editor-debug-output` | stdout/stderr/error log from the running game |
| Export | `mcp__godot__export-presets` / `export-run` | Build for target platform |
| Tool catalog | `mcp__godot__tool-catalog` | Discover hidden/dynamic tools |
| Engine version | `mcp__godot__editor-version` | Compatibility check (e.g., 4.4+ UID features) |

## Discovery: pulling in dynamic GoPeak tools

GoPeak ships with **core** tools (the table above) and **dynamic** groups that auto-load when relevant. Dynamic groups cover: scene_advanced, uid, import_export, autoload, runtime, animation, plugin, input, tilemap, audio, navigation, theme_ui, asset_store, testing, dx_tools, intent_tracking, class_advanced, lsp, dap, version_gate.

To use a capability not in the core table:

1. **Search the catalog**:
   ```
   mcp__godot__tool-catalog query "screenshot"
   ```
   Returns matching tools and activates the relevant dynamic group.

2. **Load the schema** if you need to call a newly-surfaced tool:
   ```
   ToolSearch select:<exact_tool_name>
   ```

3. **Call it** like any other MCP tool.

Common capabilities to discover this way:
- **Game viewport screenshots** — search `screenshot` / `capture` (runtime group)
- **Input injection** for automated playtests — search `input` / `inject`
- **DAP-style step debugging** — search `debugger` / `breakpoint` / `step`
- **CC0 asset library lookup** — search `asset` (asset_store group)
- **TileMap layer edits** — search `tilemap`

If a search returns nothing useful, fall back to file-based approaches or ask the user.

## Inspect-before-edit discipline

Before any change that touches the engine state, gather evidence:

- **Before editing a node**: `mcp__godot__scene-nodes` (full tree) or `mcp__godot__scene-node-properties` (one node). Both are cheap; reading a whole `.tscn` through `Read` is usually wasteful.
- **Before running the game**: `mcp__godot__editor-status` (bridge up) + `mcp__godot__runtime-status` (no stale game process).
- **After editing a script**: `mcp__godot__lsp-diagnostics` on the file. Don't claim "the script is correct" without this.
- **After running the game**: `mcp__godot__editor-debug-output` to confirm no runtime errors.
- **After saving a scene**: re-run `mcp__godot__scene-nodes` to confirm the tree shape matches expectation.

Build a small QA inventory before any task with more than two steps:
1. List what you'll change.
2. For each change, decide what evidence proves it worked (scene tree state, LSP clean, runtime log line, screenshot if relevant).
3. Add at least two off-happy-path checks for fragile changes (e.g., collision still works after moving a node, signal still fires after renaming a method).

## Common recipes

### Create a new scene with a root node

```
mcp__godot__scene-create path="res://scenes/my_scene.tscn" rootType="Node3D" rootName="MyScene"
```

Then add children with `scene-node-add` under `parentPath="."`.

### Add a node and set one property

```
mcp__godot__scene-node-add scenePath=... parentPath="." nodeType="Camera3D" nodeName="MainCam"
mcp__godot__scene-node-set scenePath=... nodePath="MainCam" properties={ "fov": 70.0 }
mcp__godot__scene-save scenePath=...
```

### Run game and check for errors

```
mcp__godot__editor-status        # bridge connected?
mcp__godot__editor-run           # launch
mcp__godot__runtime-status       # is it running?
mcp__godot__editor-debug-output  # logs
mcp__godot__editor-stop          # tear down
```

### Take a screenshot during a running game

The screenshot tool is in the runtime dynamic group, so:

```
mcp__godot__tool-catalog query="screenshot"
# pick the right tool name, e.g. mcp__godot__runtime-screenshot
ToolSearch select:mcp__godot__runtime-screenshot
mcp__godot__runtime-screenshot   # call it
```

### Connect a signal between two nodes

```
mcp__godot__signal-connect scenePath=... fromNodePath="Area" signalName="body_entered" toNodePath="." method="_on_body_entered"
```

### Gate advice on Godot version

```
mcp__godot__editor-version
# returns e.g. "4.6.3.stable.official.7d41c59c4"
```

Use the version string to choose appropriate APIs:

| Version | What unlocks |
|---|---|
| 4.2+ | `AnimationMixer` base class for `AnimationPlayer`/`AnimationTree` |
| 4.3+ | `TileMapLayer` (replaces deprecated `TileMap`), `Parallax2D` (replaces `ParallaxBackground`/`ParallaxLayer`) |
| 4.4+ | `.uid` companion files, `@export_tool_button` inspector buttons |
| 4.6+ | Jolt as default 3D physics, `IKModifier3D` with TwoBoneIK/FABRIK/CCDIK solvers, SSR rewrite, glow pre-tonemap |

If the user is on an older 4.x, recommend the older API rather than the newest one — or, if the older API is awkward, recommend an upgrade (4.x is largely backwards-compatible). Don't silently suggest 4.6-only APIs to a 4.3 user.

### Diagnose a "script broken" report

```
mcp__godot__lsp-diagnostics file="res://scripts/player.gd"
```

Returns parse errors, type errors, and warnings. Fix them in the file directly with `Read` + `Edit`.

## Anti-patterns

- **Don't read whole `.tscn` files via `Read`** when `mcp__godot__scene-nodes` answers the question. Tree dumps are large; targeted inspection is cheaper.
- **Don't call old `godot_*` tool names**. GoPeak uses `mcp__godot__*`. If you see a guide or skill referencing `godot_connect`, `godot_editor_get_scene_tree`, `godot_runtime_*` — those are from a different MCP server (Coding-Solo's `godot-mcp`). Translate before acting.
- **Don't ignore `editor-status.connected: false`**. Most editor-side tools will silently no-op or error. Fix the bridge first.
- **Don't trust runtime tools without `runtime-status: running`**. If the game isn't actually live, screenshot/input/inject calls will fail.
- **Don't make large speculative rewrites**. Smallest meaningful change → verify → repeat. This is faster than a big change that needs debugging.
- **Don't assume Godot 3 syntax**. Godot 4 changed almost everything (`yield` → `await`, `connect("sig", self, "m")` → `sig.connect(callable)`, `instance()` → `instantiate()`, `export` → `@export`, layers start at 1).

## When the user expects "live editor" to mean the open editor

If the user is talking about "the scene I just opened in Godot", treat the connected editor's project path (`editor-status.projectPath`) as the source of truth. Do not waste time reconciling it with the shell's working directory unless the task explicitly needs both.

## When in doubt

- `mcp__godot__editor-version` — confirms which Godot you're targeting. Version drift matters: `AnimationMixer` (4.2+), `TileMapLayer` / `Parallax2D` (4.3+), `.uid` for scripts (4.4+), `@export_tool_button` (4.4+), Jolt as default 3D physics (4.6+).
- `mcp__godot__tool-catalog` with no query — lists everything available.
- `Read` the file directly — sometimes the simplest answer.
