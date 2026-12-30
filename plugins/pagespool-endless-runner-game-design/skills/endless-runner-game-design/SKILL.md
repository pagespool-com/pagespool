---
name: endless-runner-game-design
description: "Use when someone wants an endless runner made, continued or changed: a figure that runs by itself, three lanes, jump, slide, dodge, coins, power-ups, a temple, city or space, in 3D or 2D, or one like a known runner they name, in any language (Endlosläufer, juego de correr sin fin). Also for \"go on with\" and the name of a game made here. Makes a finished game in Godot for the browser, Windows or an Android phone. Not for a jump and run with levels, a race with cars, a running app or training plan, an error in someone's own Godot project, Unity or Roblox."
---

# Endless Runner Game Design

The connector builds it in Godot: never download Godot, never write HTML instead. Own names, no known brand.

- The track is data: `track.gd` without nodes makes rows of obstacles from patterns (low: jump, high: slide, full: change lane, moving ones), by speed and a seed. The screen only draws it.
- The test: in the editor only (`if OS.has_feature("editor")`), `_ready()` runs 200 tracks of 3 minutes without drawing: a solver that needs 0.35 s between two moves looks for a way through, and a middling player who errs in 1 of 12 moves runs along. It prints tracks without a way, the narrowest time between two forced moves, the seconds the middling player lasts (a tenth, half, nine tenths), coins a minute.
- Right is: no track without a way, never below 0.45 s between two forced moves, the middling player lasts 40 to 90 seconds.
- Speed: brisk from the first second, grows for two minutes, then stays. Early key presses count for 0.15 s, and a jump still works 0.1 s after the edge.
- Its name holds no words of a known runner, not even in part.
- New game: straight to `build_godot_game`; its answer holds the printed lines; at most two repairs, then hand it over. "No way through", "too fast", new obstacles or power-ups: `play_test_godot_project` with `project` and changes until the lines are right, then one build. Tell them the numbers before and after.
- The runner is seen from behind all the time, so it decides: 12 parts and more with knees and elbows that bend, arms against legs, hips that turn, a lean into the lane, a real jump, a slide, a stumble; hair or a scarf that flies. Dust, squash on landing, camera that widens with speed.
- The world changes every 400 metres: gate, bridge, cave, sunset. Coins in arcs that show the way. Shop with figures, saved best run.
- Window: stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up, no emoji or arrows; panels with set_anchors_and_offsets_preset().
- Light: sun with shadows, energy 0.8, ambient 0.4, both ground colours of the sky = its horizon colour, filmic tone mapping, fog. Many equal things as one `MultiMesh`. MSAA and glow never in project.godot.
- Never `:=`: write `var p: Vector3 = a[i]`. A dictionary gets all its keys when it is made.
- Keys, swipes, both from the start. `keys`: editor keys 1, 2 show metre 1,200 and the shop.
- `project.godot` names the system: `config/description="web"` unless they name one, a phone: `android`. A game made before: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over the links, the controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
