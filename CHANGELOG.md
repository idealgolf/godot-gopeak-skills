# Changelog

All notable changes to this project will be documented in this file.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/).

## [Unreleased]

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
