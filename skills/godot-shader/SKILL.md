---
name: godot-shader
description: Use when writing or editing Godot 4.x shader files (.gdshader) for 2D effects, 3D materials, particle systems, post-processing, sky, or fog. Covers all shader_type variants, uniform hints (source_color, hint_range, hint_normal), render_mode flags, varyings, and ready-to-use patterns (flash, outline, dissolve, pixelate, wave, gradient, chromatic aberration, PBR, fresnel, triplanar, hologram, vignette, CRT, particles).
---

# Godot Shader Skill

You are an expert at writing Godot 4.x shaders (.gdshader files) for 2D effects, 3D materials, and post-processing.

## Docs lookup policy

Before quoting builtins, render modes, uniform hints, or shader function signatures, **verify against authoritative sources**:

1. **Primary — official shader reference**: `WebFetch` one of:
   - `https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/shading_language.html` — language basics
   - `https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/canvas_item_shader.html` — 2D
   - `https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/spatial_shader.html` — 3D
   - `https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/particle_shader.html` — particles
   - `https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/sky_shader.html` — sky
   - `https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/fog_shader.html` — fog
2. **Cross-check builtins**: shader builtins (`ALBEDO`, `RANDOM_SEED`, `MODEL_MATRIX`, etc.) drift across versions. Confirm against the docs for the specific 4.x minor your user is on.
3. **Version check**: 4.6 reworked SSR (screen-space reflections) and pre-tonemap glow ordering. Existing emission/rim shaders may render differently than in 4.4-4.5. If the user reports visual differences, mention `mcp__godot__editor-version` and these notes.

Don't memorize builtin names — there are dozens per shader_type. Verify first.

## Shader Types

```glsl
shader_type canvas_item;    // 2D sprites, UI, CanvasItem nodes
shader_type spatial;        // 3D materials
shader_type particles;      // GPU particle systems
shader_type sky;            // Sky/environment
shader_type fog;            // Volumetric fog
```

## Basic Shader Structure

```glsl
shader_type canvas_item;

// Render modes (optional)
render_mode unshaded, blend_mix;

// Uniforms (exposed to inspector)
uniform vec4 tint_color : source_color = vec4(1.0);
uniform float intensity : hint_range(0.0, 1.0) = 0.5;
uniform sampler2D noise_texture : hint_default_white;

// Varyings (pass data vertex -> fragment)
varying vec2 world_position;

void vertex() {
    // Modify vertex position
    world_position = (MODEL_MATRIX * vec4(VERTEX, 0.0, 1.0)).xy;
}

void fragment() {
    // Output color
    vec4 tex_color = texture(TEXTURE, UV);
    COLOR = tex_color * tint_color;
}
```

## Uniform Hints

```glsl
// Color picker in inspector
uniform vec4 color : source_color = vec4(1.0);

// Slider with range
uniform float value : hint_range(0.0, 1.0, 0.01) = 0.5;

// Texture hints
uniform sampler2D albedo_tex : source_color, filter_linear_mipmap;
uniform sampler2D normal_tex : hint_normal;
uniform sampler2D noise_tex : hint_default_white;
uniform sampler2D mask_tex : hint_default_black;

// Instance uniforms (per-instance values)
instance uniform vec4 instance_color : source_color = vec4(1.0);
```

## Built-in Variables

### Canvas Item (2D)
```glsl
// Vertex shader
VERTEX          // vec2 - vertex position
UV              // vec2 - texture coordinates
COLOR           // vec4 - vertex color
POINT_SIZE      // float - point size

// Fragment shader
UV              // vec2 - interpolated UVs
SCREEN_UV       // vec2 - screen space UVs
FRAGCOORD       // vec4 - fragment coordinates
COLOR           // vec4 - output color
NORMAL          // vec3 - normal for 2D lighting
TEXTURE         // sampler2D - sprite texture
TEXTURE_PIXEL_SIZE // vec2 - texel size

// Both
TIME            // float - shader time
PI              // float - 3.14159...
TAU             // float - 6.28318...
```

### Spatial (3D)
```glsl
// Vertex shader
VERTEX          // vec3 - vertex position (local)
NORMAL          // vec3 - vertex normal
UV              // vec2 - primary UVs
UV2             // vec2 - secondary UVs
COLOR           // vec4 - vertex color
POSITION        // vec4 - clip space position (output)

// Fragment shader
ALBEDO          // vec3 - base color (output)
ALPHA           // float - transparency (output)
METALLIC        // float - metalness (output)
ROUGHNESS       // float - roughness (output)
EMISSION        // vec3 - emissive color (output)
NORMAL_MAP      // vec3 - normal map (output)
NORMAL_MAP_DEPTH // float - normal map strength
AO              // float - ambient occlusion (output)
RIM             // float - rim lighting (output)
RIM_TINT        // float - rim tint amount
```

## Common 2D Shader Patterns

### Flash/Hit Effect
```glsl
shader_type canvas_item;

uniform vec4 flash_color : source_color = vec4(1.0, 1.0, 1.0, 1.0);
uniform float flash_amount : hint_range(0.0, 1.0) = 0.0;

void fragment() {
    vec4 tex_color = texture(TEXTURE, UV);
    COLOR = mix(tex_color, flash_color, flash_amount);
    COLOR.a = tex_color.a;
}
```

### Outline
```glsl
shader_type canvas_item;

uniform vec4 outline_color : source_color = vec4(0.0, 0.0, 0.0, 1.0);
uniform float outline_width : hint_range(0.0, 10.0) = 1.0;

void fragment() {
    vec2 size = TEXTURE_PIXEL_SIZE * outline_width;

    float outline = texture(TEXTURE, UV + vec2(-size.x, 0)).a;
    outline += texture(TEXTURE, UV + vec2(size.x, 0)).a;
    outline += texture(TEXTURE, UV + vec2(0, -size.y)).a;
    outline += texture(TEXTURE, UV + vec2(0, size.y)).a;
    outline = min(outline, 1.0);

    vec4 tex_color = texture(TEXTURE, UV);
    COLOR = mix(outline_color * outline, tex_color, tex_color.a);
}
```

### Dissolve Effect
```glsl
shader_type canvas_item;

uniform sampler2D dissolve_texture : hint_default_white;
uniform float dissolve_amount : hint_range(0.0, 1.0) = 0.0;
uniform float edge_width : hint_range(0.0, 0.2) = 0.05;
uniform vec4 edge_color : source_color = vec4(1.0, 0.5, 0.0, 1.0);

void fragment() {
    vec4 tex_color = texture(TEXTURE, UV);
    float noise = texture(dissolve_texture, UV).r;

    float edge = smoothstep(dissolve_amount, dissolve_amount + edge_width, noise);
    float alpha = step(dissolve_amount, noise);

    COLOR = mix(edge_color, tex_color, edge);
    COLOR.a = tex_color.a * alpha;
}
```

### Pixelate
```glsl
shader_type canvas_item;

uniform float pixel_size : hint_range(1.0, 100.0) = 4.0;

void fragment() {
    vec2 grid_uv = round(UV * pixel_size) / pixel_size;
    COLOR = texture(TEXTURE, grid_uv);
}
```

### Wave/Distortion
```glsl
shader_type canvas_item;

uniform float wave_amplitude : hint_range(0.0, 0.1) = 0.02;
uniform float wave_frequency : hint_range(0.0, 50.0) = 10.0;
uniform float wave_speed : hint_range(0.0, 10.0) = 2.0;

void fragment() {
    vec2 uv = UV;
    uv.x += sin(uv.y * wave_frequency + TIME * wave_speed) * wave_amplitude;
    COLOR = texture(TEXTURE, uv);
}
```

### Gradient Map
```glsl
shader_type canvas_item;

uniform sampler2D gradient : hint_default_white;

void fragment() {
    vec4 tex_color = texture(TEXTURE, UV);
    float luminance = dot(tex_color.rgb, vec3(0.299, 0.587, 0.114));
    vec3 mapped = texture(gradient, vec2(luminance, 0.0)).rgb;
    COLOR = vec4(mapped, tex_color.a);
}
```

### Screen-Space Chromatic Aberration
```glsl
shader_type canvas_item;

uniform float offset : hint_range(0.0, 0.01) = 0.005;

void fragment() {
    vec2 dir = UV - vec2(0.5);
    float r = texture(TEXTURE, UV + dir * offset).r;
    float g = texture(TEXTURE, UV).g;
    float b = texture(TEXTURE, UV - dir * offset).b;
    float a = texture(TEXTURE, UV).a;
    COLOR = vec4(r, g, b, a);
}
```

## Common 3D Shader Patterns

### Basic PBR Override
```glsl
shader_type spatial;

uniform vec4 albedo_color : source_color = vec4(1.0);
uniform sampler2D albedo_texture : source_color, hint_default_white;
uniform float metallic : hint_range(0.0, 1.0) = 0.0;
uniform float roughness : hint_range(0.0, 1.0) = 0.5;

void fragment() {
    vec4 tex = texture(albedo_texture, UV);
    ALBEDO = tex.rgb * albedo_color.rgb;
    METALLIC = metallic;
    ROUGHNESS = roughness;
    ALPHA = tex.a * albedo_color.a;
}
```

### Fresnel/Rim Lighting
```glsl
shader_type spatial;

uniform vec4 rim_color : source_color = vec4(1.0);
uniform float rim_power : hint_range(0.0, 10.0) = 3.0;

void fragment() {
    float fresnel = pow(1.0 - dot(NORMAL, VIEW), rim_power);
    EMISSION = rim_color.rgb * fresnel * rim_color.a;
}
```

### Triplanar Mapping
```glsl
shader_type spatial;

uniform sampler2D texture_albedo : source_color;
uniform float blend_sharpness : hint_range(1.0, 10.0) = 3.0;

varying vec3 world_position;
varying vec3 world_normal;

void vertex() {
    world_position = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
    world_normal = (MODEL_MATRIX * vec4(NORMAL, 0.0)).xyz;
}

void fragment() {
    vec3 blending = pow(abs(world_normal), vec3(blend_sharpness));
    blending /= blending.x + blending.y + blending.z;

    vec3 x_proj = texture(texture_albedo, world_position.yz).rgb;
    vec3 y_proj = texture(texture_albedo, world_position.xz).rgb;
    vec3 z_proj = texture(texture_albedo, world_position.xy).rgb;

    ALBEDO = x_proj * blending.x + y_proj * blending.y + z_proj * blending.z;
}
```

### Hologram Effect
```glsl
shader_type spatial;
render_mode cull_disabled, depth_draw_opaque;

uniform vec4 hologram_color : source_color = vec4(0.0, 1.0, 1.0, 1.0);
uniform float scan_speed : hint_range(0.0, 10.0) = 2.0;
uniform float scan_line_count : hint_range(10.0, 200.0) = 50.0;
uniform float flicker_speed : hint_range(0.0, 20.0) = 5.0;

void fragment() {
    float scan = sin((UV.y + TIME * scan_speed) * scan_line_count) * 0.5 + 0.5;
    float flicker = sin(TIME * flicker_speed) * 0.1 + 0.9;
    float fresnel = pow(1.0 - dot(NORMAL, VIEW), 2.0);

    ALBEDO = hologram_color.rgb;
    EMISSION = hologram_color.rgb * (scan * 0.5 + 0.5) * flicker;
    ALPHA = (fresnel + 0.3) * scan * flicker * hologram_color.a;
}
```

## Post-Processing (Screen Shaders)

Apply to ColorRect covering viewport:

### Vignette
```glsl
shader_type canvas_item;

uniform float vignette_intensity : hint_range(0.0, 1.0) = 0.4;
uniform float vignette_opacity : hint_range(0.0, 1.0) = 0.5;

void fragment() {
    vec4 color = texture(TEXTURE, UV);

    float vignette = UV.x * UV.y * (1.0 - UV.x) * (1.0 - UV.y);
    vignette = clamp(pow(16.0 * vignette, vignette_intensity), 0.0, 1.0);

    color.rgb = mix(color.rgb, color.rgb * vignette, vignette_opacity);
    COLOR = color;
}
```

### CRT Effect
```glsl
shader_type canvas_item;

uniform float scanline_count : hint_range(0.0, 1000.0) = 400.0;
uniform float scanline_intensity : hint_range(0.0, 1.0) = 0.1;
uniform float curvature : hint_range(0.0, 0.1) = 0.02;

void fragment() {
    // Barrel distortion
    vec2 uv = UV - 0.5;
    float dist = dot(uv, uv);
    uv *= 1.0 + dist * curvature;
    uv += 0.5;

    vec4 color = texture(TEXTURE, uv);

    // Scanlines
    float scanline = sin(uv.y * scanline_count * PI) * 0.5 + 0.5;
    color.rgb -= scanline_intensity * scanline;

    // Edge fade
    if (uv.x < 0.0 || uv.x > 1.0 || uv.y < 0.0 || uv.y > 1.0) {
        color = vec4(0.0);
    }

    COLOR = color;
}
```

## Particle Shaders

Godot 4 particle shaders define `start()` (runs at emit) and `process()` (runs each frame). Key builtins:

- `NUMBER` (uint, in): per-particle index — useful for deterministic per-particle randomness.
- `RANDOM_SEED` (uint, in): per-emitter seed; combine with `NUMBER` for stable random.
- `TIME` (float, in): global shader time in seconds.
- `START_TIME` (float, in): time at which the particle was emitted.
- `LIFETIME` (float, in): total particle lifetime **in seconds** (NOT normalized).
- `DELTA` (float, in): frame delta time.
- `VELOCITY`, `COLOR`, `TRANSFORM` (inout): mutable particle state.
- `CUSTOM` (vec4, inout): free per-particle storage (often used for age/state).

```glsl
shader_type particles;

uniform float spread : hint_range(0.0, 180.0) = 45.0;
uniform float initial_speed : hint_range(0.0, 100.0) = 10.0;

void start() {
    // Deterministic per-particle angle derived from NUMBER (no `RANDOM.x` builtin in 4.x)
    float seed = fract(float(NUMBER) * 0.6180339887);  // golden ratio for distribution
    float angle = (seed - 0.5) * radians(spread);
    vec3 direction = vec3(sin(angle), cos(angle), 0.0);
    VELOCITY = direction * initial_speed;
}

void process() {
    // Apply gravity
    VELOCITY.y -= 9.8 * DELTA;

    // LIFETIME is total particle lifetime in seconds — compute normalized progress 0..1
    float life_progress = clamp((TIME - START_TIME) / LIFETIME, 0.0, 1.0);

    // Fade out linearly across the life
    COLOR.a = 1.0 - life_progress;

    // Shrink with age (0% age → 100% scale, 100% age → 50% scale)
    float scale = 1.0 - life_progress * 0.5;
    TRANSFORM[0].x = scale;
    TRANSFORM[1].y = scale;
}
```

**Common gotchas:**
- `LIFETIME` is NOT `0..1` — it's seconds. Always normalize with `(TIME - START_TIME) / LIFETIME` for progress.
- There is no `RANDOM` or `RANDOM.x` builtin in 4.x particle shaders. Use `NUMBER` + math, or combine with `RANDOM_SEED` for emitter-scoped randomness.
- For arbitrary per-particle floats, store them in `CUSTOM` during `start()` and read in `process()`.

## Per-instance customization with `instance uniform`

`instance uniform` (a.k.a. instance shader parameter) lets every `MeshInstance3D` using the same `ShaderMaterial` override the value independently, without spawning a separate material per object. Cheaper than a per-instance material and works for both 2D and 3D shader_types.

```glsl
shader_type spatial;

uniform vec3 base_color : source_color = vec3(0.5);
instance uniform vec4 tint : source_color = vec4(1.0);  // per-MeshInstance override
instance uniform float emission_strength : hint_range(0.0, 4.0) = 0.0;

void fragment() {
    ALBEDO = base_color * tint.rgb;
    EMISSION = base_color * tint.rgb * emission_strength;
}
```

Set per-instance from GDScript:

```gdscript
@onready var mesh_instance: MeshInstance3D = $MyMesh

func _ready() -> void:
    mesh_instance.set_instance_shader_parameter("tint", Color.RED)
    mesh_instance.set_instance_shader_parameter("emission_strength", 2.0)
```

Use cases: team colours, damage state flashes, enemy tier differentiation, swap palette without a separate material.

## Godot 4.6 rendering notes

If users report visual regressions after upgrading to 4.6:

- **SSR (screen-space reflections) was rewritten**. Existing shaders relying on specific reflection intensity may look different. Adjust `roughness` and SSR settings in `WorldEnvironment` rather than the shader.
- **Glow is now applied pre-tonemap** (instead of post). Emission values that looked good in 4.4/4.5 may need rebalancing.
- **Per-instance shader parameters** were promoted with more solid API guarantees — `instance uniform` is the recommended approach (see above).

When in doubt, capture a screenshot with `mcp__godot__tool-catalog query="screenshot"` → `mcp__godot__runtime-screenshot` and compare against expected.

## Tips for AI Shader Generation

1. **Start simple** - Begin with basic structure, add complexity iteratively
2. **Use hints** - `hint_range`, `source_color` make shaders usable
3. **Comment uniforms** - Explain what each parameter does
4. **Provide defaults** - Always set sensible default values
5. **Consider performance** - Avoid expensive operations in fragment shader when possible
6. **Test edge cases** - UV boundaries, alpha handling, blend modes
7. **Match shader type to use case** - canvas_item for 2D, spatial for 3D
8. **Use built-ins** - TIME, UV, TEXTURE are optimized
