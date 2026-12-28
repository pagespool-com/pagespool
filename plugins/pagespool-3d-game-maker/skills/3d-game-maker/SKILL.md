---
name: 3d-game-maker
description: "Use when someone wants a 3D game made, continued or changed: racing, driving, flying, a shooter, open world, adventure, survival or a soulslike, or one like a big 3D game they name. Makes a finished game that runs in the browser, on Windows or on Android. Not for a 2D game or a game that doesn't say 3D and isn't of such a kind, a script or an error in someone's own Godot project, Unity, Unreal Engine or Roblox, a single 3D model, a landscape or a visual effect."
---

# 3D Game Maker

The connector builds it in the Godot engine. Never download or compile Godot, and don't write a web page with three.js instead.

- Big idea (open world, GTA, soulslike): one finished part, such as one district with a car and three jobs. Say so in one sentence, and what could come next. Own names and figures, none from a known game.
- Title screen with controls and Play; a goal, score, an end, restart.
- The window scales: stretch mode `canvas_items`, aspect `expand`, and in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`, or everything shrinks to half on a phone held upright. Texts wrap, and they and the buttons fit side by side into 720. Upright, the camera stands further back.
- Write the type of a value from an array or dictionary (`var p: Vector3 = points[i]`, not `:=`), or the script doesn't start.
- Looks: sun with shadows, sky, fog, filmic tone mapping. Figures, cars and houses of several shaped parts, never one bare box. The camera follows smoothly and stays out of walls.
- Moving things feel heavy: acceleration, tilt, dust, sound made in code.
- Straight to `build_godot_game`; no system named: `web`. Touch buttons on Android and, when there is a touchscreen, in the web version too; text a phone can show. Build again only for a fault in the pictures or errors.
- 3D is drawn slowly here: play at most 4 seconds in one test, and don't test what the build has already shown.
- A game made before: `open_saved_godot_game`, then its `project` and only what is different.

Hand over the links, the controls and three ideas for the next change.
