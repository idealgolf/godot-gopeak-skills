# Changelog

All notable changes to this project will be documented in this file.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.1] — 2026-05-22

Currency patch — corrects content drift discovered via a Godot 4.6 documentation
audit. No new features; no breaking changes.

### Fixed

- **godot-shader / Particle Shaders** — rewrote the example. The previous
  version referenced a non-existent `RANDOM.x` builtin and treated `LIFETIME`
  as a normalized 0..1 value (it is total particle lifetime in seconds in
  Godot 4.x). New example uses `NUMBER`-derived deterministic randomness
  and computes `life_progress = (TIME - START_TIME) / LIFETIME`. Added a
  builtins reference table and gotchas note.
- **godot-scene-design / Level/World hierarchy** — replaced the deprecated
  `ParallaxBackground` → `ParallaxLayer` pair with `Parallax2D` (recommended
  in Godot 4.3+). Removed the "or TileMap for older" hint — `TileMap` is
  deprecated in favour of `TileMapLayer`.
- **godot-scene-design / 2D Visual Nodes table** — added `Parallax2D` and
  annotated `TileMapLayer` as the 4.3+ replacement for `TileMap`.
- **godot-workflow** — corrected version annotation for `AnimationMixer`
  (4.2, not 4.3); expanded the version-drift note to cover `TileMapLayer`,
  `Parallax2D`, `.uid` files, `@export_tool_button`, and Jolt-as-default.

### Changed

- **godot-code-gen / Annotations** — extended the `@export_*` reference to
  cover all variants supported in 4.6: `@export_multiline`,
  `@export_global_file/dir`, `@export_flags_2d/3d_physics/render/navigation`,
  `@export_exp_easing`, `@export_placeholder`, `@export_custom`,
  `@export_tool_button` (4.4+), `@export_storage`, `@export_color_no_alpha`,
  `@export_group/subgroup/category`. Added per-variant explanations.

## [1.0.0] — 2026-05-22

### Added

- Initial release with 4 skills:
  - `godot-code-gen` — GDScript 4.x patterns: type hints, signals, state machines,
    CharacterBody, Resource classes, async/await, tweens, input handling.
  - `godot-scene-design` — TSCN format, node hierarchies for player/enemy/UI/level,
    collision layers, groups, scene instancing, AnimationPlayer setup.
  - `godot-shader` — All shader_type variants, uniforms with hints, 2D effects
    (flash, outline, dissolve, pixelate, wave, gradient, chromatic aberration),
    3D effects (PBR, fresnel, triplanar, hologram), post-processing (vignette,
    CRT), particle shaders.
  - `godot-workflow` — Workflow for working through GoPeak MCP: tool catalog,
    file-vs-live-vs-runtime decision tree, inspect-before-edit discipline,
    discovery of dynamically-loaded GoPeak tools.

- Marketplace and plugin manifests (`.claude-plugin/marketplace.json`,
  `.claude-plugin/plugin.json`).
- Documentation: README, CONTRIBUTING, LICENSE.

### Notes

Content for `godot-code-gen`, `godot-scene-design`, and `godot-shader` is adapted
verbatim from upstream [`alexmeckes/godot-claude-skills`](https://github.com/alexmeckes/godot-claude-skills)
(MIT-licensed). The `godot-workflow` skill is newly authored to bridge the gap
between upstream's `godot_*` tool conventions and our GoPeak MCP namespace
(`mcp__godot__*`).
