---
name: desktop-app-design
description: "Use when someone wants a small program for the computer made, continued or changed: a desktop app, an .exe, a tracker, timer, calculator, list, planner, stock list, dashboard or office tool, \"go on with\" and the name of a program made here, in any language (Programm, logiciel). Makes a finished Windows program in Godot that saves its data. Not for games, phone apps, websites, online services, spreadsheets, a script for the command line, or an error in someone's own code."
---

# Desktop App Design

The connector is called Game Builder, but its engine makes programs too: use it, never Python, HTML or a download. Straight to `build_godot_game`, target `windows` (Mac, Linux: `web`), no play test: each call costs a run, again only for a visible fault.

- No title screen: it opens on the work itself. Sound only as a signal, such as a timer's bell.
- Renderer gl_compatibility, `run/low_processor_mode=true`, `boot_splash/show_image=false`, window 960 x 640, get_window().min_size the same, no stretch setting: the test then shows the whole window.
- Main node: set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT). A larger window means more rows and wider panels, no empty half. Tables: `Tree`, set_column_expand_ratio() from 1 to 5, larger numbers do nothing.
- `SystemFont` "Segoe UI", 15 px; the total, clock or result is the largest text. White panels on pale grey, one accent, a theme for every control (dropdown lists too) and state, .svg for ticked and empty boxes.
- The first field has the focus; Enter adds and goes on (`keep_editing_on_text_submit = true`, else typing stops), Del removes, Ctrl+Z brings back, double click changes a row.
- Numbers with comma or point; wrong input gets a line at the field.
- Saves after every change in `user://`; running times by the clock. CSV by native `FileDialog` (web: a download).
- Empty: one sentence what to do. `if OS.has_feature("editor")`: ten example rows, nothing saved. `keys` type a short entry and Enter, the first `at` 0.5: later, the test clicks a button itself.
- Never write `:=`. Write the type: `var p: Vector2 = list[i]`. No emoji or arrow signs.

Made before: `open_saved_godot_game`, build only the differences, same system, same `title` (else the data are gone); old data still loads. `project.godot` names the system: `config/description="windows"`.

It can't read other programs or remind while closed; the internet can't be tested here. Hand over links, how to start it, keys, three next steps.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
