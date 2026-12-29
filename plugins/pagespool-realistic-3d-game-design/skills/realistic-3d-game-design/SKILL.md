---
name: realistic-3d-game-design
description: "Use when someone wants a 3D game that looks real made, continued or changed, or better light, weather, water or surfaces for a 3D game made here (\"go on with\" its name): realistic graphics, shadows, fog, rain, snow, a forest, the sea, a wet street, in any language. Makes a finished game for the browser, Windows or Android. Not for a tank, racing or horror game, a picture or film, a 3D model to print, the terrain of a real place, Unity, Unreal Engine, Roblox, or someone's own Godot project."
---

# Realistic 3D Game Design

Never download Godot: the connector has it. One small, dense place, a goal of three minutes, first person by default. Own names.

**Look**
- Light first: one low warm sun, cool sky; at night few lamps, walls still readable. AgX, weak glow, saturation 0.9.
- Fog in the horizon's color, sun rays as additive quads; rain, dust, mist near you. No grain.
- Never plain color: `NoiseTexture2D` (256) with a ramp, another as normal map, uv1_triplanar. Nothing twice alike: turn, scale, tint.
- Leaves, grass: cut shapes on crossed cards, `MultiMesh`, one shader with wind. At most 60 trees, 2,500 tufts near the way; fog and dark trunks close it.
- Wet ground, calm water: the scene mirrored below a half-clear surface with a normal map. Sea: vertex waves, two moving normal maps, foam.

**Engine**
- Drawing is slow here, which is no refusal; shaders cost most. Five materials, shadows from one light, ambient light from a color, reflected_light_source disabled, no SSAO, no loop in a fragment shader, no list searched for each plant, no MSAA in project.godot (in code, unless the video adapter is "llvmpipe"). "too_slow": a loop, or a script builds the scene too slowly, never a reason for a coarser picture.
- `renderer/rendering_method="gl_compatibility"`: players see these pictures.
- Title, bright buttons, controls, pause. Touch: stick, look area. `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up; wrap only with a set width, never buttons. No emoji, arrows.
- Never `:=`, it stops scripts: `var p: Vector3 = a[i]`.
- New or changed: straight to `build_godot_game`, `web` unless named; no play test, no test code. Rebuild only for faults you see.
- `project.godot` names the system: `config/description="web"`. Older game: `open_saved_godot_game`, then `project` plus changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three next steps for the look. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
