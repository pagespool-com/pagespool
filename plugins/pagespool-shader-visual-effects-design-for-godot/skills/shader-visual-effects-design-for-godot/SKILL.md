---
name: shader-visual-effects-design-for-godot
description: "Use when someone wants a shader or a visual effect for a Godot game made, changed or repaired: water, lava, fire, smoke, grass in the wind, toon look, outline, dissolve, hologram, portal, shield, snow, rain, explosions, particles, a screen effect, or a pasted .gdshader with an error, in any language. Runs it in Godot and shows it moving, then hands over the files to copy. Also for \"go on with\" and the name of an effect made here. Not for a whole game, Unity, Unreal Engine, Minecraft shader packs, Blender, a web page or a video."
---

# Shader & Visual Effects Design for Godot

Never answer from reading alone: a shader is judged by its picture. The connector has Godot.

- One small stage per effect, saved as a project: the effect on a fitting thing (water around rocks, fire on a torch), a plain grey one beside it, a sun, a dark and a light ground. Camera near and far.
- Written for what they have: 2D or 3D, their Godot version, Compatibility, Mobile or Forward+; nothing said: a shader that runs in all three. The test draws with Compatibility: no hint_normal_roughness_texture there. Depth turns into a position in two ways: `vec3(SCREEN_UV, depth) * 2.0 - 1.0` there, `vec3(SCREEN_UV * 2.0 - 1.0, depth)` in the other two; write both, `#if CURRENT_RENDERER == RENDERER_COMPATIBILITY`, and say that only the first was run.
- Every value they may want to turn is a `uniform` with a range, a group and a good start: colours, speed, scale, width of the foam.
- `play_test_godot_project`, 3 seconds. In a new effect the stage changes by itself: second 1 near, 2 far, 3 the other light, so that one run shows all. Look at each picture: does it move, does it repeat like tiles, does it flicker, is it too bright, does it look like plastic (roughness, fewer highlights, colour by depth)? Better it until you would show it to a customer, at most three runs a wish.
- A taste is a choice: with "calmer", "more like a comic", put three versions side by side in one run and let them choose.
- "It flickers", "it is black", "error in line 12": see the fault first with their code, then repair it and show both pictures.
- Never `:=` in scripts. No pictures from files: noise comes from `NoiseTexture2D` or from a function in the shader.

Hand over the `.gdshader` in full, where it goes (node, material, the settings), a small table of the values to turn, and `build_godot_game` as `web` if they want to see it move: the project's ZIP holds the scene. Three effects that would fit next. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
