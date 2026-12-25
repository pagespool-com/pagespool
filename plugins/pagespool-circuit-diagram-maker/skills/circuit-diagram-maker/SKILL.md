---
name: circuit-diagram-maker
description: Use when someone wants a circuit diagram, a schematic or a wiring diagram drawn, such as a battery with a switch and an LED, resistors in series and in parallel for a physics lesson, an Arduino, ESP32 or Raspberry Pi with sensors, LEDs, a relay, a pump or a motor, a transistor or amplifier circuit, a power supply with a transformer and a rectifier, a dimmer, or a light switched from two places. Draws the parts with the usual US or European symbols, names, values and pins, each pin on the side the person wants, and if wanted a list of the parts to buy and a few lines of explanation under the drawing. In any language, as PDF, PNG and SVG. It is a drawing and simulates, calculates or checks nothing. Not for circuit boards, breadboard pictures, logic gates, the wiring plan of a house, or repairing a device.
---

# Circuit diagram maker

Draw the diagram of a circuit from its description, with `draw_circuit_diagram`.

The tool draws what you give it and checks nothing. So the circuit has to be right before you call.

## Work out the circuit first

- Use the parts, values and pins that the person named. If something is missing that a circuit of this kind needs, such as the resistor for an LED or the diode across a relay's coil, add it and say so.
- If they named no pins, choose ones that can do the job on that board and list them in your answer. Use the names printed on the board. If you don't know the pins of a module, ask, or say that they have to be compared with the board.
- If the description contains a mistake, such as an LED without a resistor or 5 V on a 3.3 V pin, say so before or with the drawing. Draw it as asked only when the mistake is the point, as in a lesson.

## Two forms

- **Without a chip:** `source`, and in `circuit` the parts in the order the current passes them. `parallel` holds branches side by side, `two_way` a light switched from two places, `bridge` a measuring bridge.
- **With a chip, a module, a transistor, a relay, a transformer or a mains plug:** `devices` and `connections`, one connection for each wire, with the parts that sit on it. Every device needs its own connection to the supply and to ground.

For the second form:

- Where several wires meet, name the same pin in each connection. Where no pin is, give each the same `label:`, and the tool draws them as one wire with a dot.
- Supply and ground are the words `supply` and `ground`, never a label.
- Use the symbol for a part that has one, such as `transformer`, `bridge_rectifier`, `voltage_reference` for a TL431 or `triac`. `module` is for boards and sockets without a symbol.
- A diode or LED points from `from` to `to`. A diode across a motor or a coil turns against the current by itself.
- The device you name first stands leftmost, and parts between the same two points stand from left to right in the order you give them.
- `side` puts a pin on the side of the box that the person asked for.

## Words on the sheet

- `parts_list` prints what to buy under the drawing, counted, such as 3 × Resistor 220 Ω with R1, R2 and R3. Set it to true when the person wants to buy or lay out the parts, and give every part a `value` then, so that they know which one to buy. Chips and boards are in the list too. What has no symbol, such as a breadboard, cables or a USB cable, goes into `text_below`. If the sheet isn't in English, `kind_names` gives a word for each type in the list, such as Widerstand for resistor.
- `text_below` prints what the reader needs in words right under the drawing: how the circuit works, the steps of a lesson or the answer to a task. Up to about six short lines, and nothing that the picture already says. Leave it out when nobody needs it.
- `warning` is one sentence nobody may miss, in a red frame. Leave it out otherwise.
- `paper` is letter for the United States and Canada, a4 elsewhere. If the person doesn't say where they are, go by their spelling and units.

`symbols` is iec for readers in Europe and us elsewhere. Write values as the person does, with the unit. In a chat that isn't in English, fill in `labels` and `language`.

## Mains voltage

Set `mains` to true for everything that is fed from a wall socket or the wiring of a house. The sheet then has a line that says it is an unchecked sketch and work for an electrician. Say the same in your answer, and give no steps for doing the work.

## Check the drawing

Go through `connections` in `facts` wire by wire and compare them with what you planned: is every part there, does each LED and diode point the right way, does every device have supply and ground? Look at the picture for texts that overlap and for pieces that hang loose. `pins_not_on_the_side_asked_for` names pins that had to go to another side, so pass that on. If something is wrong, correct it and call once more.

## Hand it over

1. The link to the PDF, which works for 60 minutes, and the SVG or PNG for a document.
2. A short list of the connections or of the parts, whichever helps to build it.
3. What you chose or added.
4. Which side is plus for parts where it matters, such as an electrolytic capacitor or an active buzzer.
5. If a wire is drawn as the same name at both ends, that these two ends belong together.
6. One sentence that the drawing wasn't simulated or checked. Never call a circuit safe or tested.

Point to the link, since the person may not see the picture you got.

## What it can't do

- Circuit boards, breadboard pictures, logic gates and wiring plans of a house.
- More than 12 devices, such as chips, modules, transistors, relays and transformers, in one drawing. Split the circuit into parts that share labels.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tool is missing: the person has to connect the connector on this plugin's page first.
