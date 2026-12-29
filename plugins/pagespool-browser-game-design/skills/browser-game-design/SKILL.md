---
name: browser-game-design
description: "Use when someone wants a browser game, web game, online game or HTML5 game made, continued or changed, or a game to send to friends, put on a website or play from a link. Also for \"go on with\" and the name of a game made here. Makes one finished HTML file that plays on computers and phones. Not for a game for Windows, an app store, Unity or Roblox, a script or an error in someone's own Godot project, a website without a game, or tips on which games to play."
---

# Browser Game Design

The connector builds it in Godot: never download Godot, never write HTML instead.

- `target`: always `web`. Big Play button, clear in ten seconds, rounds of one to two minutes, Again at once.
- The date is the seed: everybody gets the same course that day. End card for a screenshot, dark on light: title, date, score, medal.
- It can't go online: "with friends" means that course or two players on one keyboard. Say so.
- Stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text size 24 and up. The scene fills wide and upright windows, no plain borders. Keys, mouse, touch, and on touchscreens the texts name taps; accents work, no emoji or arrows.
- Figures: .svg files with outline and highlight; layers, crumbs, shake, coded sounds with a button. Harder every 20 s.
- Never `:=`, it often stops the script; write `var p: Vector2 = points[i]`. A dictionary gets all its keys when it is made.
- Keys 1, 2, 3 jump to the middle, the last seconds, the end card, only `if OS.has_feature("editor")`.
- Straight to `build_godot_game`. Its test sees 4 seconds, so `keys`: start at 0.3, then 1, 2, 3 at 1.2, 2.2, 3.2 (pictures at 2, 3, 4). No second run without a visible fault or error.
- Saved game: `open_saved_godot_game`, then `project` plus changes.

Hand over the link (gone after 60 minutes: send the file or upload it to itch.io), controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
