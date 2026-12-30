---
name: life-simulator-game-design
description: "Use when someone wants a life simulator, career, president or country simulator made, continued or changed: a life or a rule played year by year with choices, events, money, family, health and luck, a politician, athlete or rock star career, or one like a known text life game they name, in any language (Lebenssimulator, simulador de vida). Also for \"go on with\" and the name of a game made here. Makes a finished game in Godot for the browser, Windows or Android. Not for a 3D open world, a visual novel, a farm or shop to run, advice for their real life, an error in someone's own Godot project, Unity or Roblox."
---

# Life Simulator Game Design

The connector builds it in Godot: never download Godot, never write HTML instead. Own names, no known brand. Politics only with invented countries, parties and people.

- Events are data in `events.gd`: age from, to, what must be true, text, two to four choices, effects, chance. At least 120 in the first version, more for the places, jobs and jokes they name; short, concrete, with a consequence that comes back years later. Texts in their language.
- The rules live in `life.gd` without nodes: `year(state)`, `choose(state, i)`. Player and test use them.
- The test: in the editor only (`if OS.has_feature("editor")`), `_ready()` lives 1,000 lives in all without drawing, in at most 8 seconds (the server stops a longer start), in three ways: at random, careful, greedy. It prints the ages at the end (a tenth, half, nine tenths), money at 30 and 60, events seen twice in one life, events that never come, choices that are always better.
- Right is: half of the lives reach 70, a tenth ends before 45, nothing repeats within a life unless it should, no event never comes, no choice is always better.
- New game: straight to `build_godot_game`; its answer holds the printed lines; at most two repairs, then hand it over. "They die too early", "always the same", new jobs or places: `play_test_godot_project` with `project` and changes until the lines are right, then one build. Tell them the numbers before and after.
- The screen is no dark list: a drawn face that grows older with the hair and clothes of the life, a home that changes with money, four bars, the big button for the next year, a diary to scroll, an obituary at the end to share, and a family that goes on.
- Saves by itself; several lives side by side.
- Main node `Node2D`; stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`. The scene fills wide and upright windows; text 24 and up, bright buttons, no emoji or arrows; panels with set_anchors_and_offsets_preset().
- Never `:=`: write `var p: Vector2 = a[i]`. A dictionary gets all its keys when it is made.
- `keys`: editor keys 1, 2, 3 show the ages 17, 45 and the end.
- `project.godot` names the system: `config/description="web"` unless they name one, a phone: `android`. A game made before: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over the links, the controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
