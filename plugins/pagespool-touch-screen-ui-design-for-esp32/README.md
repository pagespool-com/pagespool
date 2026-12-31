# Touch Screen UI Design for ESP32

Describe the screen you want for an ESP32 project. Claude writes the sketch, runs it with the display and the sensors that are wired to it, touches every button and looks at the result.

## What you can ask

- "Make a touch screen for my greenhouse: temperature, soil moisture, a button that waters for four seconds and a page with settings."
- "I need a dashboard for an ESP32 with a 2.8 inch display that shows three room temperatures and switches two relays."
- "Make a thermostat for an ESP32 with a touch display: plus and minus, the temperature of the room and a light that shows when it heats."

## What you get

- The sketch as an .ino file for the Arduino editor, with the pins of every part
- A picture of the display and everything wired to it at up to six moments of the run
- run.html, a film of the run that plays in your browser. You can't operate the screen there
- A list of what each part did and when, and what the sketch wrote to the serial monitor

The project is saved. Ask for another page, a different color or one more sensor, also in another chat.

## What it can't do

The drivers for displays, sensors, LED strips and motors are stand-ins written by Pagespool. So a run doesn't find a wrong driver setting or a wrong wire between the board and a part, and it can't promise that the sketch works on your board. Set up the driver for your own display first and compare the pins with your wires.

A run says nothing about voltages, currents, the board's memory, the reach of the radio or the sound of a buzzer.

LVGL runs on the ESP32 boards here. On an Arduino Uno, Nano or Mega the screen is drawn with a smaller library.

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
