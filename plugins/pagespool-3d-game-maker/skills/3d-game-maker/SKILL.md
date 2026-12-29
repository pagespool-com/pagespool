---
name: 3d-game-maker
description: "Use when someone wants a 3D game made, continued or changed: racing, driving, flying, a shooter, open world, adventure, survival or a soulslike, or one like a big 3D game they name. Makes a finished game that runs in the browser, on Windows or on Android. Not for a 2D game or a game that doesn't say 3D and isn't of such a kind, a script or an error in someone's own Godot project, Unity, Unreal Engine or Roblox, a single 3D model, a landscape or a visual effect."
---

# 3D Game Maker

The connector builds it in the Godot engine. Never download or compile Godot, and don't write a web page with three.js instead.

- Big idea (open world, GTA, soulslike): one finished part, such as one district with a car and three jobs. Say so in one sentence, and what could come next. Own names and figures, none from a known game.
- Title over the lit scene, never on black: name large, the hero beside the text and not behind it, controls on a dark panel, one bright Play button. A goal, score, pause, an end, restart, saved best score.
- The window scales: stretch mode `canvas_items`, aspect `expand`, and in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`, or everything shrinks to half on a phone held upright. Texts and buttons fit side by side into 720; text size 24 and up. Wrap a text only with a set width, never on buttons. Panels: set_anchors_and_offsets_preset(), never set_anchors_preset(); two in one column share a `VBoxContainer`. At the right edge also `grow_horizontal = Control.GROW_DIRECTION_BEGIN`, at the bottom edge the same with grow_vertical, or a button there is cut off. No arrow signs or emoji. Upright, the camera stands further back.
- Never write `:=`. Write every type (`var p: Vector3 = points[i]`), or the script doesn't start. A dictionary gets all its keys when it is made.
- Looks: sun with shadows, sky, fog, filmic tone mapping. By day sun energy 0.8, ambient light 0.4 and no ground colour above 0.6 (snow `Color(0.52, 0.56, 0.6)`), or snow, sand and pavement wash out. Always set both ground colours of the sky, bottom and horizon, to its horizon colour: the default is a dark band behind the land. Shadows from one or two lights, floors in big pieces, many equal things as one `MultiMesh`. Figures, cars and houses of several shaped parts, never one bare box. The camera follows smoothly and stays out of walls.
- Moving things feel heavy: acceleration, tilt, dust, sound made in code. Enemies turn away when stuck, and each of their states lasts at least two seconds, or they freeze.
- New or changed, straight to `build_godot_game`: no play test, no test code in the game, each call costs a run. It plays the game itself; 3D is drawn slowly there, so 4 seconds at most. `keys` start after second 1: before that, the test presses Play itself. To show the boss or the end in the same build, add a key that works only `if OS.has_feature("editor")` and press it at second 1.2; the test ends at second 4. Build again only for a fault in the pictures or errors, or when a button "did not react".
- No system named: `web`. Touch buttons on Android and, when there is a touchscreen, in the web version too, read in _unhandled_input(); pause is a `Button`.
- `project.godot` names the system: `config/description="web"`. A game made before: `open_saved_godot_game`, then its `project` and only what is different, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over the links, the controls and three ideas for the next change.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
