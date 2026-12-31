---
name: robot-rc-car-design-for-3d-printing
description: "Use when someone wants to build a robot or a radio-controlled model from 3D printed parts: a robot arm, gripper hand, walking robot, hexapod, rover, robot car, balancing robot, pan and tilt head, an RC car, truck, crawler or boat, its chassis, suspension or steering. Also for every change to one. Designs the parts around the real servos and motors in OpenSCAD, moves every joint to find where it hits, and gives the STL files. Not for wiring or a program alone, a mount or case that stands still, gears or a mechanism without a robot, a drone that has to fly, or a robot in a game or picture."
---

# Robot & RC Car Design for 3D Printing

The connector has OpenSCAD with BOSL2: install nothing. Don't ask first; name what you assumed.

**Plan**
- Which servo or motor sits in each joint, what carries the weight, where battery, board and cables go. Weak servos (SG90) only at the far end. Reckon the shoulder: weight times reach against the servo's kg cm, half of it as reserve, and say the number.
- Bought parts are plain bodies in real sizes: SG90 22.8 x 12.2 x 22.7, ears 32.3, shaft 6 from one end; MG996R 40.7 x 19.7 x 42.9, ears 54.5, holes 49.5 x 10; N20 motor 12 x 10 x 24; TT motor 70 x 22.5 x 18.8; 18650 cell 18.6 x 65.2; 608 bearing 22 x 8 x 7. Another one: look its size up or say what to measure.
- The servo horn sits in a pocket and is screwed. The far side of every joint has a pin or a bearing, so no servo carries weight on its shaft alone. Gaps: 0.3 mm to turn, 0.2 to press on.
- Each part prints flat on its largest face, 220 x 220 mm at most.

**The first call has everything**
`test_moving_parts_in_openscad` once, with the whole `code` and all `parts`. No preview before it and no STL call after it: its zip has an STL of every printed part.
- One module per part, drawn in its assembled place, sizes as named values on top, `$fn = 64`. Shared movements are functions of `t` in the code, `t` from 0 to 1.
- `parts`: each one with `shape`, `move` where it moves, `print` where it prints lying another way. Frame, axles and screws are parts too; what is bought gets `bought: true`.
- A pair that is meant to touch or bite goes into `may_touch`. Parts that never move against each other may touch without it.
- Move every joint over its whole way, one after the other, then together: `t` cut into sections. Steering left and right with the springs in and out. 36 to 48 `steps`.

**Then**
Look at the picture and read `collisions`, `too_close` and `loose_pieces`. Mend all of it in ONE call: `design_id` with `changes` to the code, and `parts` for a movement that differs. Work out the new sizes on paper first; two such calls are enough as a rule. What stays open you name instead of testing on. After an error OpenSCAD reports, `design_id` with `changes` too, never the whole code again. Every later wish is one more call like that.

**Own shapes only.** No body, badge or name of a car maker, and no known robot or figure from a film, a game or a brand. Say so in one sentence and offer a design of your own in the same spirit, such as a boxy off-road truck.

**Hand over** the film, the zip (links work 60 minutes), what to buy, the order of putting it together, the angles that are free as limits for the program, and a short test program for the servos if there are any. Say in how many positions it was tested, and that nothing between them was. Weight, friction, springs and bending were not calculated; your shoulder number is a rough one. The design is saved, so any later chat goes on with it. Three next steps, such as a longer arm or a camera mount.

If the tool says that today's runs are used up, begin the answer with that, don't call again, and hand over the code, which also opens in OpenSCAD on a computer. Tools missing: connect them on this plugin's page.
