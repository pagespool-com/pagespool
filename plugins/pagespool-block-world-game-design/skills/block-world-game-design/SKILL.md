---
name: block-world-game-design
description: "Use when someone wants a game made of blocks or voxels made, continued or changed: digging, building, caves, crafting, creatures at night, a sandbox like a big block game they name, 3D or seen from the side, in any language (Klötzchenspiel, juego de bloques). Also for \"go on with\" and the name of a world made here. Makes a finished game in Godot for the browser, Windows or Android. Not for a mod, map, plugin or building for Minecraft itself, Roblox, a survival game without blocks, stacking or falling block puzzles, an error in someone's own Godot project or Unity."
---

# Block World Game Design

The connector builds it in Godot: never download Godot, never write HTML instead. Own names, no known brand, and neither the look nor the blocks or creatures of a known block game, also when they name it.

- Chunks of 16 x 16 x 48 as `PackedByteArray`, one `ArrayMesh` each with only the visible faces, colours and corner shading in the vertices, one material, a pattern from a small texture made in code. Never a node or a `BoxMesh` for a block. Walking and digging ask the blocks themselves, no collision shapes.
- One chunk per picture at most, nearest first; edges are built from the neighbours' blocks without waiting for them; far ones go. Seen: 5 chunks in the browser and on a phone, fog hides the rest.
- `world.gd` without the screen: `block(x, y, z)`, `set_block()`, `raycast()`, `save()`. Only changed blocks are saved.
- The test: in the editor only (`if OS.has_feature("editor")`), key T lets a program walk 200 blocks, dig into a cave, build a wall and come back, and prints: milliseconds to build a chunk (middle, worst), chunks waiting, triangles, falls through the ground, whether the cave has a way in from outside, whether the saved world is the same after loading.
- Right is: worst chunk below 12 ms, nobody falls through, at most 3 chunks waiting, a cave within 40 blocks of the start.
- New world: straight to `build_godot_game`; at most two repairs, then hand it over. "It lags", new blocks, creatures, crafting: `play_test_godot_project` with key T at 1.2, `project` and changes, until the lines are right, then one build. Tell them the numbers before and after.
- A world of its own that nobody takes for the famous one: before the first line choose a place and a material, from their wish or by yourself: islands of glazed clay, a desert of striped sandstone, an autumn moor of slate and rust-red heather, a coral reef that has dried out. From it come everything else: five or six colours that fit together, ground that is not green on brown, at least two shapes of land (terraces, arches, pillars, bowls), plants that are not a cube of leaves on a post, creatures and names of blocks. Say in one sentence what kind of world it is.
- Blocks with a drawn pattern each (waves, layers, facets, weave, glaze), 32 x 32 pixels, made in code, `TEXTURE_FILTER_LINEAR_WITH_MIPMAPS`, a lighter line at the upper edges: no speckled square pixels.
- Screen: the chosen block large at the lower left with its name and number, the others small in a curve or a column beside it; health as a ring or a thin line. No row of nine squares at the bottom centre, no hearts, no blocky hand.
- Nice from the first second: soft light, fog in the colour of the sky, a far view with one thing to walk to, water or a gorge. Broken blocks crumble, sounds from code. Mining takes time by tool; keys 1 to 9 and the wheel choose.
- Window: stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up, no emoji or arrows; panels with set_anchors_and_offsets_preset().
- Light: pale ground (sand, snow, clay) gets block colours of at most 0.7, or the sun turns it white. Sun with shadows, energy 0.8, ambient 0.4, both ground colours of the sky = its horizon colour, filmic tone mapping, fog. Many equal things as one `MultiMesh`. MSAA and glow never in project.godot.
- Never `:=`: write `var p: Vector3 = a[i]`. A dictionary gets all its keys when it is made.
- Touch: left thumb walks, right one looks, buttons for dig, build, jump.
- `project.godot` names the system: `config/description="web"` unless they name one, a phone: `android`. A game made before: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over the links, the controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
