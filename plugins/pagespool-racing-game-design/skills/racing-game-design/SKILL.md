---
name: racing-game-design
description: "Use when someone wants a racing or driving game made, continued or changed, 3D or 2D: a car, kart, truck, motorbike or offroad game, a race track to drive on, drifting, rivals, laps, in any language (jeu de voiture, Autorennen, juego de carreras). Makes a finished game for the browser, Windows or Android. Not for a VR headset, other kinds of games, racing news, a car model to print, an error in someone's own Godot project, Unity, Unreal Engine or Roblox."
---

# Racing Game Design

The connector builds it in Godot; never download it. 3D unless 2D is said. New or changed, straight to `build_godot_game`: no play test, no test code, each call costs a run. Again only for a visible fault. No system named: `web`.

- One closed `Curve3D`, 12 to 20 points: straight, hairpin, S, rise. It gives road, barriers, rivals, laps, minimap; stretches 30 m apart.
- Car in code, no `VehicleBody3D`: full speed after 4 seconds, steering so weak at full speed that the hairpin needs the drift (slips, fills a boost). It slides along barriers.
- Speed: posts every 10 m, lagging camera, view 65 to 85 degrees, motor tone, dust.
- Title: name large, controls; countdown, rivals that brake and stay near, three laps of 35 s, place, saved best time, restart.
- Five things along the road (`MultiMesh`), one sun with shadows, fog. No noise in shaders: phones stutter.
- Stretch `canvas_items`, aspect `expand`, `get_window().content_scale_size = Vector2i(720, 720)`. Touch, read in _unhandled_input(): gas by itself, halves steer, drift. Pause is a `Button`.
- Never write `:=`. Write the type: `var p: Vector3 = list[i]`. One wrong guess stops all. Panels: set_anchors_and_offsets_preset(), never set_anchors_preset(). No arrow signs or emoji.
- `project.godot` names the system: `config/description="web"`. Made before: `open_saved_godot_game`, then build only the differences for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three fitting next steps.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
