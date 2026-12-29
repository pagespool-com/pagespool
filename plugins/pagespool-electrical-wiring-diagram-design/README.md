# Electrical Wiring Diagram Design

Describe the wiring in your own words and get the diagram to print: a panel with a new circuit, light switches, a motor with its contactor, a PLC or a sensor.

## What you can ask

- "Draw the wiring of a 50 amp 240 volt circuit from my 225 amp main panel to an outside disconnect for a hot tub."
- "Draw a direct-on-line starter for a three-phase motor, with contactor, overload relay and start and stop buttons."
- "Show how a 24 V proximity sensor with a brown, a blue and a black wire is connected to a PLC input."

## What you get

- A wiring diagram as PDF, PNG and SVG, with the names of the terminals
- Fuses in the US or European form, switches, push buttons, lamps and coils with their symbols, breaker poles and contactor contacts as switches, and panels, motors, sensors and controllers as boxes with their terminals
- For a motor, the power circuit and the control circuit
- A table of the connections, to compare with what is there
- What Claude assumed, such as wire colors and sizes

## What it can't do

The diagram is a sketch. Nothing is calculated, simulated or checked against a code or standard, and work on house or mains voltage is for an electrician, who checks the diagram first. Claude gives no steps for work on house or mains voltage.

It draws which terminal goes to which. It draws no floor plan with outlets and cables, no cabinet layout, no circuit boards and no logic of a PLC program. It can't look at a photo of your panel and tell what is wrong there.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A diagram takes one run, and so does a changed one. It can have up to 12 parts with several pins, such as chips, modules, transistors and relays, and 80 connections. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the parts and connections of the circuit and the texts on the sheet to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the circuit or the texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Diagrams are drawn with [Schemdraw](https://schemdraw.readthedocs.io/), a free program by Collin J. Delker. Pagespool is not affiliated with him.
