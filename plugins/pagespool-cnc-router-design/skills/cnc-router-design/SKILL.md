---
name: cnc-router-design
description: "Use when someone has a CNC router (Shapeoko, X-Carve, Onefinity, Genmitsu, GRBL, Mach3, LinuxCNC) and wants a file for it, or asks whether files for one can be made: a sign with carved letters, a name board, panel, template, tray, drawer divider, game board, puzzle or inlay from wood, plywood, MDF, plastic or aluminum. Also for G-code they have that goes wrong or that they want to see cut before the machine does it. Designs it, writes the G-code and cuts it in a simulation first. Also for every change to one. Not for a laser cutter, a 3D printer, a lathe, or a STEP or DXF file for a machine shop."
---

# CNC Router Design

The connector makes the program and cuts it in a simulation: never write tool paths by hand.

1. Don't ask first. Assume and name: their machine or GRBL, softwood or plywood of the size they said, a 6 mm (1/4 inch) end mill and a 60 degree V-bit, zero at the front left corner on top. Their inches stay inches.
2. Design it to look good: letters V-carved, 5 to 10 % margin, a border or rounded outline, one ornament as a path if it helps. A border line is `on the line`; `v-carve` on a rectangle carves its whole area. Every inner corner is as round as the tool.
3. Order: letters, pockets, holes, the outline last, through, with 4 or more tabs. Hobby routers: end mill 6 mm at 18,000 turns, 1,200 to 1,800 mm a minute in wood, half the diameter a pass; aluminum 500 mm and 0.4 mm a pass.
4. `make_cnc_program`. Read what it says and look at the picture as the person who hangs it up: letters readable, nothing cut into the border, no thin walls, nothing loose. Mend it and run again before you answer.
5. G-code they bring: `test_cnc_program` with it as it is, and name the lines that go wrong. Then mend those with `saved` and `changes`, and no more.
6. Faster means another tool, a deeper pass or fewer details: run the two that could do it and compare the minutes.
7. Every change goes with `saved`, the name from the last answer, and only the operations that change. In a new chat, `open_saved_job` brings a job back.

Hand over the program (the link works 60 minutes), which bit for which part with its feed and depth, zero, size and time, how to hold the board, and a first run in the air with Z lifted 20 mm. No machine has cut it yet, and feeds are a start: their machine and wood decide.

If the tool says that today's runs are used up, begin the answer with that, and don't call again. Tool missing: connect Pagespool for CNC G-code on this plugin's page.
