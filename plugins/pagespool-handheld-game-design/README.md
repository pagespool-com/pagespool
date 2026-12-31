# Handheld Game Design

Describe a small game for a console that you build yourself. Claude writes the sketch, plays it on a simulated display with your buttons and looks at the pictures.

## What you can ask

- "Make a game for my ESP32 with a 2.8 inch display and four buttons: a lighthouse that shows boats the way past the rocks."
- "I have an Arduino Nano, a 0.96 inch OLED and two buttons. Make a little jumping game with a high score."
- "Make a space shooter for an ESP32 with a 2.8 inch display, three buttons and a buzzer, with a boss after every third wave."

## What you get

- The sketch as an .ino file for the Arduino editor, with the pins of every part
- A picture of the display, the buttons and the buzzer at up to six moments of the game
- run.html, a film of the run that plays in your browser. The game itself is played on your board, not there
- A list of when each button was pressed and what the game wrote about points and lives

The project is saved. Ask for a boss, a second level or a slower start, also in another chat.

Games get names, figures and levels of their own. Ask for a known game, and Claude makes one that plays in a similar way in a world of its own.

## What it can't do

The drivers for displays, sensors, LED strips and motors are stand-ins written by Pagespool. So a run doesn't find a wrong driver setting or a wrong wire between the board and a part, and it can't promise that the sketch works on your board. Set up the driver for your own display first and compare the pins with your wires.

A run says nothing about voltages, currents, the board's memory, the reach of the radio or the sound of a buzzer.

There are no ROM files and no emulator here, and the game does not run on a phone or a PC.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each sketch that runs to its end is one run. A sketch that doesn't compile, crashes or hangs uses none, and neither does opening or deleting a saved project. A sketch has up to 80,000 bytes, 30 parts and 60 steps, and runs for up to 600 seconds of the board's time. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the sketch, its title, the list of parts, the steps of the run and any answers you give for a web service to api.pagespool.com. Pagespool runs the sketch in a program without a network, whose copy is deleted when the call ends. It saves the sketch with its title, parts and steps in your account, with one earlier version, so that you can go on later: for 7 days after its last use, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a project and it is deleted at once. The finished files wait on the server for 60 minutes behind their download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the sketch was. They don't contain its title, its text or its pictures.

If your sketch holds a Wi-Fi password or a key, leave it out of the chat and put it in on your own computer.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Libraries

Pages with buttons, sliders and gauges are drawn by [LVGL](https://lvgl.io/), and JSON is read by [ArduinoJson](https://arduinojson.org/). The simulated board and the stand-ins for the other libraries are Pagespool's own code.

## Trademarks

ESP32 is a trademark of Espressif Systems (Shanghai) Co., Ltd. Arduino® is a trademark of Arduino S.r.l. The other product names here belong to their owners. Pagespool is an independent service and not affiliated with or endorsed by Espressif, Arduino or any of the others.
