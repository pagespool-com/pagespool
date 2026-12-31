---
name: real-city-game-design
description: "Use when someone wants a game set in a real town, city, village or street made, continued or changed: \"drive through my own town\", \"put my city into the game\", their neighborhood, a named square, stadium or station, by car, by bike or on foot, as a race, a delivery, a taxi or a walk, in any language (Spiel in meiner Stadt, juego en mi ciudad). It uses the real map. Also for \"go on with\" and the name of a game made here. Makes a finished 3D game for the browser, Windows or Android. Not for an invented city, a city builder, a map to print, navigation, a model to print, Minecraft, Unity, Unreal Engine or Roblox."
---

# Real City Game Design

The connector builds it in Godot: never download Godot, never invent streets.

**The place**
- First `get_real_place_for_godot` with the place they named: a landmark, a square or a station, not a whole city. Somebody's home: take the street or square beside it. It uses no run, saves a project with the real streets, houses, water, parks and rails, and shows the map: is it the right place?
- A start or goal outside the square: the same tool with `project` and a larger square (size_m up to 2000) or another middle.
- The script `city.gd` does streets and houses; its functions stand in the answer. In `_ready()`: `City.light(self, "day")` (or evening, night, winter), then `City.build(self)`.

**The game**
- One mission that fits the place: a fare to the station, bread to the cafes, people to the arena. Three goals in a row, points, a best result that stays saved. The time comes from the length of `City.route` (10 meters a second plus 20 seconds), because streets wind; three times the straight line means that the road leaves the square, so take another goal or a larger square.
- Starts, goals, parcels and cars come from the map, never from typed meters: `City.nearest_road(City.spot("name"))` is where one stops. `City.spot` answers `Vector3.INF` for a name it lacks, so take names from the list. In an old town the nearest street for cars can be far (`distance`): say so in the passenger's words, or make it a walk.
- After every step `City.slide(position, radius)`, or a car goes through walls. Heavy steering, weak at speed. The camera behind never enters a house (`City.blocked`): there it comes closer and higher.
- The way: `City.route(from, to)` as arrows on the road and on a round map from `City.picture(512)`. Other cars follow routes too, on the side people drive on there; they brake for the player.
- Make it theirs: `City.leave_out(at)` before `City.build`, then a shape of your own on that outline for the two landmarks they would look for (dome, spire, gate). Street names when you turn in. Colors of that town in `City.look`.

**The build**
- Window: stretch is set. In `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up, no emoji or arrow signs; panels with set_anchors_and_offsets_preset(). Touch from the start if DisplayServer.is_touchscreen_available(). After `City.build`: `City.credit_label.add_theme_font_size_override("font_size", 20)`; it stays in sight, nothing lies on it. No MSAA or glow in project.godot.
- Never `:=`: write `var p: Vector3 = a[i]`.
- Straight to `build_godot_game`, `web` unless named, with keys that drive; at most two repairs. `if OS.has_feature("editor")` the title is skipped, for the pictures.
- "I can drive through houses", traffic, a new mission: `play_test_godot_project` with `project` and changes, where, in the editor only, a program drives along `City.route` and prints meters, hits and goals reached. Then one build.
- `project.godot` names the system: `config/description="web"`. A game made before: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over links, controls, what is guessed on the map, the credit with its link, and three next steps, one of them the next quarter. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
