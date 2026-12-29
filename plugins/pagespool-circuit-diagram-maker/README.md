# Circuit Diagram Maker

Describe a circuit in your own words and get its diagram with the usual symbols, for a report, a manual or the project on your desk.

## What you can ask

- "Draw a circuit diagram with a 9 V battery, a switch, a 330 ohm resistor and a red LED."
- "Draw the wiring of my parking helper: an Arduino Uno with an HC-SR04 distance sensor, trigger on D9 and echo on D10, a green LED on D4 and a red LED on D5, each with 220 ohms, and a buzzer on D6."
- "Draw a circuit with a 12 V battery with a 100 ohm resistor in series, followed by two branches side by side, a 220 ohm resistor and a lamp."
- "Show how one lamp is switched from two places."

## What you get

- A diagram with parts, names, values and pins, as PDF, PNG and SVG
- US or European symbols
- Simple loops with branches, and circuits with chips, modules, transistors, relays, amplifiers, transformers and rectifiers
- A list of the parts to buy, with how many of each, if you want one
- A few lines under the drawing, such as how the circuit works or what to watch out for
- A list of the connections in the chat, to compare with your description

## What it can't do

The drawing shows the circuit as it was described. Nothing is simulated, calculated or checked for safety, so check the pins and values against your parts before you connect anything. A circuit with mains voltage is only a sketch, and work on it is for an electrician.

It makes no circuit boards, breadboard pictures, logic gates or wiring plans of a house.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A diagram takes one run, and so does a changed one. It can have up to 12 parts with several pins, such as chips, modules, transistors and relays, and 80 connections. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the parts and connections of the circuit and the texts on the sheet to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the circuit or the texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Diagrams are drawn with [Schemdraw](https://schemdraw.readthedocs.io/), a free program by Collin J. Delker. Arduino is a trademark of its owner. Pagespool is not affiliated with any of them.
