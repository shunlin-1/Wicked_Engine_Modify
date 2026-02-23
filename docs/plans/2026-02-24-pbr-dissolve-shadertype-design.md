# PBR Dissolve ShaderType Design

## Purpose
Add a new `SHADERTYPE_PBR_DISSOLVE` material type for digital twin X-ray visualization.
Building structures render as semi-transparent PBR with a world-space Y dissolve effect,
allowing users to see through walls/floors to monitor equipment (AGVs, robots) inside.

## Design Principles
- Follow existing Wicked Engine ShaderType pattern exactly (like WATER, CARTOON, UNLIT)
- No new render passes or pipeline changes - use existing transparent pass
- Minimal engine surface area - one define, one shader type, reuse existing infrastructure

## Architecture

### New ShaderType Entry
File: `WickedEngine/wiScene_Components.h`

Add `SHADERTYPE_PBR_DISSOLVE` to the enum after `SHADERTYPE_INTERIORMAPPING`.
Add `{"DISSOLVE"}` to `shaderTypeDefines[]` in `wiRenderer.cpp`.

This follows the exact pattern of every other shader type - one enum entry, one define string.

### New Material Parameters
File: `WickedEngine/wiScene_Components.h` (MaterialComponent)

```cpp
float dissolve_base_alpha = 0.5f;          // base transparency (0=invisible, 1=opaque)
float dissolve_noise_scale = 0.3f;         // noise amplitude on dissolve edge
float dissolve_edge_width = 0.5f;          // glow/fade region in world units
XMFLOAT3 dissolve_edge_color = {0, 0.5f, 1.0f}; // edge glow color
```

These get packed into the existing `ShaderMaterial` struct and uploaded via the material buffer.

### Global Dissolve Threshold
File: `WickedEngine/shaders/ShaderInterop_Renderer.h` (FrameCB)

```cpp
float dissolve_threshold; // world Y cutoff, animatable from C++/Lua
```

Exposed via `wi::renderer::SetDissolveThreshold(float y)` / `GetDissolveThreshold()`.
Lua binding: `SetDissolveThreshold(y)`.

### Shader Logic
File: `WickedEngine/shaders/objectHF.hlsli`

Inside the existing object pixel shader, guarded by `#ifdef DISSOLVE`:

1. Read `dissolve_threshold` from FrameCB (global Y cutoff)
2. Read per-material params from ShaderMaterial
3. Compute `dissolveFactor = worldPos.y - threshold + noise * noiseScale`
4. `clip(dissolveFactor)` to hard-remove pixels below threshold
5. In the edge region: fade alpha and add emissive glow
6. Apply `dissolve_base_alpha` to final alpha for overall transparency

### Serialization
Add dissolve fields to `MaterialComponent::Serialize()` with a new version jump.
Follow existing pattern: write fields after version check, read with defaults for older files.

### Editor UI
File: `Editor/MaterialWindow.cpp`

Add sliders for dissolve parameters when `SHADERTYPE_PBR_DISSOLVE` is selected.
Follow existing pattern of showing/hiding controls based on shader type.

## Files Modified (Summary)

| File | Change |
|------|--------|
| `wiScene_Components.h` | Add enum entry + material fields |
| `wiRenderer.cpp` | Add define string to `shaderTypeDefines[]` |
| `shaders/objectHF.hlsli` | Add `#ifdef DISSOLVE` block |
| `shaders/ShaderInterop_Renderer.h` | Add `dissolve_threshold` to FrameCB |
| `shaders/ShaderInterop.h` | Add dissolve fields to ShaderMaterial |
| `wiRenderer.cpp` | Add Get/Set for global threshold |
| `wiRenderer.h` | Declare Get/Set |
| `wiRenderer_BindLua.cpp` | Lua binding for threshold |
| `wiScene_Serializers.cpp` | Serialize new material fields |
| `Editor/MaterialWindow.cpp` | UI for dissolve params |
| `Editor/GraphicsWindow.cpp` | Global threshold slider (optional) |

## Rendering Behavior

- Material with `SHADERTYPE_PBR_DISSOLVE` gets `FILTER_TRANSPARENT` automatically
- Renders in the transparent pass with depth test (no depth write)
- Full PBR lighting applies (just like transparent PBR objects)
- Dissolve is purely additive shader logic, no new pipeline states needed

## What This Does NOT Change

- No new render passes
- No new PSO variants beyond the standard shader type permutation
- No changes to the opaque pipeline
- No changes to shadow rendering
- No custom shader registration (uses built-in shader type system)
