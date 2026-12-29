---
name: visual-novel-story-game-design
description: "Use when someone wants a story they can play, made, continued or changed: a visual novel, dating sim, interactive story, mystery or text adventure with choices, characters and endings, or their own story as a game. Makes a finished game that runs in the browser, on Windows or on Android. Also when they go on with a story game by its name ('go on with Six Aboard: one more ending'). Not for a story, script or novel only to read, an RPG with battles, a 3D game, a script or an error in someone's own Godot project, Ren'Py or Twine files, a board or party game, or a role-play in the chat."
---

# Visual Novel & Story Game Design

Build it at once with Pagespool Game Builder for Godot: six scenes, three places, three adults, three endings, 1,500 words.

- Title: large figures, name above, Start.
- Figures: `.svg` 900 high, reaching behind the text, hair behind and before the face, folds, shading. Faces apart: calm, happy, sad, angry. They breathe, blink, light up speaking.
- Places: `.svg` with gradients, front and back moving apart; rain or dust; chords from code. Front things (counter, rail): a strip across the lowest 260, never on the title. Upright: larger figures.
- Text: 160 characters a box, size 28, name in colour. A tap finishes the line, then goes on. Back, Save (close the file at once), Sound.
- Choices and headlines: never over a face or button; none plainly right; each is mentioned later. Dating sim: hearts you see decide the ending. Endings: "2 of 3", back to the last choice.
- Scenes as data in `story.gd`; code first walks all ways, prints dead ends.
- Main node `Node2D`: a full-window `Control` swallows taps.
- Window: `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; all fits into 720. No arrows or emoji.
- Never `:=`: write every type (`var h: int = y + 5`), or nothing starts.
- Straight to `build_godot_game`, no play tests; no system named: `web`. `keys`: `click`, not Space, to the first choice; pictures must change. Build again only after a fault or "did not react".
- `project.godot` names the system: `config/description="web"`. Made before: `open_saved_godot_game`, then only the changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three next steps for this story, no spoilers.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
