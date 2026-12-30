---
name: flight-simulator-game-design
description: "Use when someone wants a flying game or flight simulator made, continued or changed: a plane, glider, helicopter, jet, drone or dragon to fly, airports, landing, bush flying, mail and rescue flights, in 3D or 2D, in any language (Flugsimulator, juego de aviones). Also for \"go on with\" and the name of a game made here. Makes a finished game in Godot for the browser, Windows or Android. Not for a space shooter or air combat as the main thing, drone or pilot training for real, flight bookings, VR, someone's own Godot project, Unity or Roblox."
---

# Flight Simulator Game Design

The connector builds it in Godot: never download Godot, never write HTML instead. Own names, no known brand.

- Flying feels like flying: lift grows with speed squared and angle, weight, drag, thrust; it banks to turn, loses height in a turn, gets slow when it climbs, stalls softly and recovers. Everything slow and heavy: 1.5 s to full bank. Easy (it levels itself) and Real as a choice.
- All of it in `plane.gd` without the screen: `fly(state, input, delta)`, numbers in one table. Player and autopilot use it.
- The test: in the editor only (`if OS.has_feature("editor")`), `_ready()` lets an autopilot that only has the player's keys take off, climb, fly to every goal, land and stop, without drawing, and prints for each: runway used, speed, sink at touchdown, height above the ground on the way, reached or not. Also a clumsy one that reacts 0.6 s late.
- Right is: the autopilot reaches everything; the clumsy one lands on Easy in 7 of 10 tries; take-off within half of the runway; no mountain in the approach.
- Landing help: lights or rings that show the path, height and speed large, "Too fast", "Too high"; a hard landing bounces, a crash puts you back to the last airport.
- New game: straight to `build_godot_game`; its answer holds the printed lines; at most two repairs, then hand it over. "I always crash", new planes, airports or weather: `play_test_godot_project` with `project` and changes until the lines are right, then one build. Tell them the numbers and the way to land.
- World: hills from noise with colour by height, forests, a river, villages, clouds to fly through, sea; far things in the haze of fog. The plane of 15 parts at least: cabin, propeller, wheels, flaps that move. Camera behind it, a second one in the cockpit with instruments. Engine sound from code.
- Window: stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up, no emoji or arrows; panels with set_anchors_and_offsets_preset().
- Light: sun with shadows, energy 0.8, ambient 0.4, both ground colours of the sky = its horizon colour, filmic tone mapping, fog. Many equal things as one `MultiMesh`. MSAA and glow never in project.godot.
- Never `:=`: write `var p: Vector3 = a[i]`. A dictionary gets all its keys when it is made.
- `keys` from second 1.2: an editor key puts the plane in the air, one before the landing.
- `project.godot` names the system: `config/description="web"` unless they name one, a phone: `android`. A game made before: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over the links, the controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
