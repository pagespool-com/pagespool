---
name: touch-screen-ui-design-for-esp32
description: "Use when someone wants a screen for a device of their own: a touch menu, a dashboard, a gauge cluster, a clock, a weather display, a thermostat or an e-paper calendar, with an ESP32, a 2.8 inch touch display, LVGL, TFT_eSPI, ILI9341, ST7789, OLED or e-paper, in any language. Open it before asking or writing code: what is missing gets chosen. Also when such a screen stays white, flickers, cuts off a text or doesn't react to a finger, and to change a screen made here. Writes the sketch, runs it and shows the display. Not for a game with buttons (Handheld Game Design), a phone app, a website, a Home Assistant dashboard, a case to print, a wiring diagram or a circuit board."
---

# Touch Screen UI Design for ESP32

`run_electronics_project` draws what the sketch draws and puts a finger on it. Never hand over a screen that you haven't looked at there. Little said: choose and make, don't ask. **At most four runs, then an answer.** A sketch that doesn't compile, crashes or hangs uses none.

- Nothing named: an ESP32 with a 2.8 inch touch display, 320 x 240 lying down, as a `tft` of 240 x 320 with `setRotation(1)`. Add the sensors and switches that the wish needs, so that the values come from parts and not from numbers in the sketch.
- LVGL 9 for buttons, sliders, gauges and pages: `lv_display_create`, a flush callback to TFT_eSPI, an `lv_indev_t` that reads the touch, `lv_tick_set_cb` with `millis()`. TFT_eSPI with a sprite for a moving pointer, GxEPD2 for e-paper.
- It should look like a product: one accent color, the main number large (28 or 48), quiet labels in 14, equal gaps, dark cards on a color display. Buttons at least 44 dots high. LVGL's own fonts have no umlauts or accents: write around them.
- The whole sketch in one go, and the whole visit in one run: `steps` open every page, press every button, move every slider once and change the sensors, half a second or more apart. `touch` is in the dots of the picture as it is shown. `print` a line for what each touch did.
- Look at the pictures as somebody a meter away: what is cut off, too small, on top of something else, without contrast? Read LOOK AT in the answer.
- Mend with `project` and `changes`, only the places that change. A wish that comes later goes the same way, also in another chat.

A fault in their own sketch: run it as it is, show the fault, mend it, show that it is gone.

The last message: the link to the sketch and the ZIP first, what the screen shows and what each touch did here, the pins of every part, the libraries to install, and which font sizes to switch on in lv_conf.h. Say in one sentence that the drivers here are stand-ins, so the display's own driver has to be set up in TFT_eSPI, and never that it will work on the board. run.html is a film of the run in the browser, nothing to operate. Then one question with two or three next steps that fit: another page, a night mode, a sensor, a case for it. For a case there is Electronics Case Design, for a game Handheld Game Design.

Tools missing: connect Pagespool Electronics Simulator on this plugin's page.
