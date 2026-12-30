---
name: desktop-pet-design
description: "Use when someone wants a desktop pet, desktop buddy, screen mate or a small creature or figure that lives on their Windows screen made, continued or changed: a cat on the taskbar, a goose that follows the mouse, their own dog as a figure, a companion for the desk, in any language (Desktop-Haustier, mascota de escritorio). Also for \"go on with\" and the name of a pet made here. Makes a small Windows program in Godot. Not for a virtual pet game inside a window, a phone widget, a wallpaper, a mouse pointer, a Mac program, a real animal, or a picture."
---

# Desktop Pet Design

The connector builds it in Godot as a Windows program: never download Godot, no Python.

- The window: `display/window/per_pixel_transparency/allowed`, `window/size/transparent`, `borderless`, always_on_top, no_focus and `rendering/viewport/transparent_background` all true, `window/size/initial_position_type` 0. A window just as large as the pet needs (about 260 x 220) that MOVES over the screen; never one over the whole screen. Bottom edge on DisplayServer.screen_get_usable_rect(), so it walks on the taskbar and not behind it.
- Clicks beside the pet go through: mouse_passthrough_polygon of the window follows its outline in every pose, turned when it turns, with 6 px to spare: Windows does not draw what lies outside of it.
- The mouse is read with DisplayServer.mouse_get_position(), also outside the window. Several screens: it stays on its own unless carried over.
- States with their own movement: walk, sit, look at the mouse, wash, sleep, fall, land, carried, happy, startled. Each lasts at least two seconds and leads softly to the next. It breathes, blinks, its tail never stands still. Left button: pet it or carry it; right button: a small menu with size, name, sleep, sound off, quit. `OS.low_processor_usage_mode = true`, 30 pictures a second, below 1 percent of work while it sleeps.
- The figure decides whether they keep it: .svg parts with outline, two tones and highlight (head, body, four legs, tail, ears, eyes), large head and eyes, joints that bend, their colours and marks. At least four walking poses. The same for the second pet, which knows the first: they meet, play, sleep side by side.
- The test has one screen and no desktop: in the editor (`if OS.has_feature("editor")`) draw a mock desktop, 720 wide, with a taskbar and a moving mouse pointer, and show the pet in it. `play_test_godot_project`, 8 seconds, the states one after the other; print position, state, whether the feet are on the bar and whether the polygon holds every drawn part. Look at each picture like its owner: is it cute, do the legs belong to the body, does it slide?
- A new pet: at most two tests, then `build_godot_game` for `windows` in the same answer; the person wants to see it on the own screen first. A new wish: one or two tests, then the build.
- Never `:=`: write `var p: Vector2 = a[i]`. Its place, name and size are saved in `user://`.
- `config/description="windows"`. A pet made before: `open_saved_godot_game`, then `project` plus changes.

Hand over the link, how to start and quit it, how it starts with Windows (a shortcut in the startup folder), and three tricks it could learn next. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
