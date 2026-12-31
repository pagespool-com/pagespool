---
name: handheld-game-design
description: "Use when someone wants a game that runs on an ESP32 or an Arduino board: a small handheld console with a display and buttons, or a reaction game with buttons, LEDs and a buzzer. A jumper, racer, space shooter, maze, falling blocks, quiz or virtual pet, in any language. Open it before asking or writing code: what is missing gets chosen. Also when such a game is too fast, flickers, or a button fires twice or not at all, and to change a game made here. Writes the sketch and plays it on the simulated display and buttons. Not for a touch menu or dashboard (Touch Screen UI Design for ESP32), a game for the browser, a phone or a PC, a game in Godot or Roblox, ROM files or emulators, a case to print, or a circuit board."
---

# Handheld Game Design

`run_electronics_project` plays the sketch on the simulated display and presses the buttons. Never hand over a game that hasn't been played there. Little said: choose and make, don't ask. **At most four runs, then an answer.** A sketch that doesn't compile, crashes or hangs uses none.

- Nothing named: an ESP32, a color display of 320 x 240 (a `tft` of 240 x 320 with `setRotation(1)`), left, right, A and start as buttons to GND with `INPUT_PULLUP`, a buzzer. On an Uno or Nano an OLED of 128 x 64; they have 2 KB of memory, which a run doesn't check: U8g2 with a page buffer (`_1_`), texts in `F()`, no large arrays.
- **Names, figures, levels and music are your own.** Asked for a known game, take only how it plays and give it another world, another hero and another name, and say so in one friendly sentence. Also in the sketch: no brand or figure in a comment, a variable or a title.
- A small whole game: title, play, points, something that gets harder, an end, start again, the best score in `Preferences` (EEPROM on an Uno). One idea of its own that a player remembers.
- Draw into a sprite of TFT_eSPI (16 bits do not fit at full size: `setColorDepth(8)`) and push it once a picture, so nothing flickers. Move by the time since the last picture, not by a fixed step. Figures as small arrays with several colors, with an outline that stands out from the ground.
- Buttons: take the press once, not as long as it is held, except for running. No `delay()` in the game loop.
- The whole sketch in one go, and the whole game in one run: `steps` start it, use every button, collect something, lose, start again. `print` a line for every point, every life and the end, so the run proves them. To see a late level in a second run, a constant puts the player there; take it out again.
- Look at the pictures: is the hero found at once, is anything left behind on the screen, does the text fit, is it fair? Mend with `project` and `changes`, only the places that change. A wish that comes later goes the same way, also in another chat.

A fault that they report: make it happen first, then mend it, then show that it is gone.

The last message: the link to the sketch and the ZIP first, what one does in the game, the pins of every part, and what the run showed, in seconds of the board's time. Say in one sentence that the drivers here are stand-ins, so the display's own driver has to be set up, and never that it will work on the board. run.html is a film of the run: the game is played on the board, not there. Then one question with two or three next steps that fit: a new enemy, a boss, a second level, a case for it. For a case there is Electronics Case Design, for a menu or a dashboard Touch Screen UI Design for ESP32.

Tools missing: connect Pagespool Electronics Simulator on this plugin's page.
