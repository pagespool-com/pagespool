---
name: pcb-design
description: "Use when someone wants a circuit board (PCB, Platine, placa de circuito) designed or made: from an idea for a gadget, a breadboard project or a parts list, or wants Gerber files for one. Also to go on with a board made here: another part, plug, size or shape. Makes the finished board and its KiCad project. Not for checking a board file that exists already, a circuit diagram alone, house wiring or mains voltage, a case, or code."
---

# PCB Design

`design_circuit_board` makes the board in one call: it places the parts, routes the traces, has KiCad check the result and draws it. An answer with a `job_id` means that the board is still being routed: `get_circuit_board` brings it. Make a board in your first answer: a board to look at brings better answers than questions. What the person left out, you choose (the most common part) and name at the end. Ask first only if you can't tell what the gadget does.

**Circuit, from the data sheets**
- Every pin of every chip: supply, ground, enable, reset, boot, address, unused inputs. A plug to program a bare chip.
- A board the person has stays one part. By name: `Arduino Nano`, `Arduino UNO R3`, `Raspberry Pi Pico`, `WEMOS D1 mini`. Others (ESP32 board, driver) `module 2x15 25.4 mm usb bottom`: say at which end the USB socket is, and that end goes to the board's edge. A sensor or display with one row is `header 1x4`, pins in the order of the usual version. Pins on two sides are never two headers.
- No 5 V into a 3.3 V pin, no motor or strip on a chip pin. A regulator with room for 500 mA when there is radio.
- 100n per supply pin, 10u where power comes in, 100u at a motor driver. LEDs 330 to 1k. MOSFET: 100 in the gate, 100k to ground, a diode over coils. 4.7k on I2C once. USB-C: 5.1k on each CC.
- Nets named by voltage; `amps` for motors, heaters, strips.

**Board**
- Every part sits on the front. For a keyboard that means soldered switches with the LEDs beside them, no hotswap sockets: say so with the board.
- Leave size and `positions` to the tool at first. Look at the picture as somebody who solders it. Somebody who solders by hand gets through-hole parts, or 0805 and larger. Call again only for what the answer calls wrong or not finished, or for a fault in your circuit.
- When the answer says that no cable reaches a socket, use the place it names before you hand the board over.
- A change later: the whole list again with `positions` of the last answer.

Last message: links to Gerber files, KiCad project, schematic, parts list (a link works for 60 minutes; for 24 hours `get_circuit_board` gives new ones); what you assumed; how it is soldered (a chip with a pad under it needs hot air or the board house); which module pins to compare with the part in hand; that nobody has checked whether the circuit does what it is meant to do, so order the smallest number first; three next steps that fit. Tools missing: connect Pagespool for KiCad on this plugin's page.
