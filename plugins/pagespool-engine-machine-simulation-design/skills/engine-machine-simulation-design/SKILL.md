---
name: engine-machine-simulation-design
description: "Use when someone wants to see in 3D how a machine or device works or what is inside it, made, continued or changed: an engine (V8, boxer, jet, electric motor), gearbox, pump, turbine, clock, lock, robot arm, camera or any other mechanism that runs, can be cut open, slowed down or taken apart, an exploded view, an engine simulation, a model for a talk or a training, in any language (Motor-Simulation, simulación de motor). Builds an interactive 3D page as one HTML file and checks in numbers that the parts fit and move together. Not for a part to 3D print or mill, a STEP file, a technical drawing, a factory game, a repair instruction for the person's own machine, a weapon, or a film."
---

# Engine & Machine Simulation Design

`play_page` runs the page in a real browser and shows it at every position. It keeps every version.

**At most four runs, then an answer.** Several mendings in one call. Then hand over, and go on when the person has seen it.

1. Take the real thing: its main measures, the number of parts, what drives what. Say in the page which numbers are typical and which are assumed. No question before the first version.
2. Write the page into `files` of the call itself, not into the workspace first: the answer brings the finished file. An index.html and script files, `import * as THREE from 'three'`, addons from `three/addons/`. Nothing comes from the internet and no picture can be sent: take the photo surfaces of the tool (`surfaces/oak/color.jpg` and the others in its description), draw other textures on a canvas, make sounds with AudioContext.
3. One number drives everything (the angle of the crank, the time of the clock). Every other position is calculated from it: rod lengths stay the same, gears turn by their teeth, valves open at their angle, a wheel turns the way its blades ask for. Nothing is only animated to look right.
4. Metal looks like metal: an environment for reflections, the steel surface with a fine scale, rounded edges, bolts, three to five materials, a calm ground.
5. Texts 16 px and up, also on the computer: these pages are shown on a projector. Controls: run and stop, speed, cut open (clipping planes with closed faces), take apart (each part along its own way out), a click on a part shows its name and what it does.
6. Write `window.check()`: for 36 positions of one turn it returns the largest error in rod length, the smallest gap between parts that must not touch, and the ratio of the gears. `watch` is `window.check()`.
7. Then play: look at it closed, cut open and apart, and at four positions of one turn. Once with `screen: "phone"`.
8. Every change after that is a short call: `saved` with the name from the last answer, and only the `changes`. If a change made it worse, go on from the older name. In a new chat, `open_saved_page` brings the page back. Mend until no part goes through another and the numbers fit.
9. A fault the person reports: make it happen in the saved version first, then mend it, then show that it is gone.
10. Hand over the link to the file, how the machine works in four sentences, which numbers are assumed, and what could be opened up next.

Tool missing: connect Pagespool 3D Website and Game Maker for three.js on this plugin's page.
