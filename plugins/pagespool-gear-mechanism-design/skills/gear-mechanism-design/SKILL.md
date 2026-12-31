---
name: gear-mechanism-design
description: "Use when someone wants something with moving parts to print on a 3D printer: gears, a gearbox, a planetary gear, a crank, cam, linkage, hinge, latch, thread, a lid that snaps, a turntable, an iris, an automaton, a fidget toy or a moving sculpture. Also for every change to one. Moves the parts in OpenSCAD, finds where they jam, mends that and gives the STL files. Not for a robot or RC car, a new part for something that broke, a holder or box that stands still, a case for electronics, a drawer or board game insert, a CNC or STEP part, or an animation only to look at."
---

# Gear & Mechanism Design

The connector has OpenSCAD with BOSL2: install nothing. Don't ask first; name what you assumed.

**Plan** it in one sentence: what drives, what turns or slides, what holds each axle. Few parts, each printable flat without supports, 220 x 220 mm at most. Nothing may fall out: every axle has a head, a clip or a cover.
- Gears: `include <BOSL2/std.scad>` and `<BOSL2/gears.scad>`, `spur_gear(mod=, teeth=, thickness=, shaft_diam=, backlash=0.2, gear_spin=, anchor=BOTTOM)`, distance `gear_dist(mod=, teeth1=, teeth2=)`. Module 1.5 or more prints well. A partner with B teeth to the right of a gear with A teeth starts at `gear_spin=(90*(B-A)+180)/B` and turns by -A/B.
- Planetary, sun S, planets P, ring R = S + 2 x P teeth, S + R divisible by the number n of planets: on every gear `profile_shift=0`, in `gear_dist` `profile_shift1=0, profile_shift2=0`. Planet spin q = (90*(P-S)+180)/P, `ring_gear(mod=, teeth=R, thickness=, backing=4, backlash=0.2, profile_shift=0, gear_spin=(90+q)*P/R-90)`. With the ring held and the carrier at angle c, the sun turns by c*(1+R/S) and planet i moves by `rotate(c+i*360/n) right(d) rotate(-c*R/P) left(d) rotate(-i*360/n)`. Ratio 1 + R/S.
- Threads: `include <BOSL2/threading.scad>`, `threaded_rod(d=, l=, pitch=)`. The nut is a body minus `zrot(180)` of the same rod in the same place with `internal=true`, `$slop=0.15`; it moves by one pitch a turn.
- Gaps: 0.2 mm to press on, 0.3 to turn, 0.4 for parts printed in place. A 5 mm motor shaft with a flat: 5.2 and 4.7.
- Printed in one piece, already put together: only then one `convert_openscad_code_to_stl` at the end, with all parts in the position they print in.
- A snap or a latch bends in life and is rigid here: test the way without the hook, or put the pair into `may_touch` and say so.

**The first call has everything**
`test_moving_parts_in_openscad` once, with the whole `code` and all `parts`. No preview before it and no STL call after it: its zip has an STL of every printed part.
- One module per part, drawn in its assembled place, sizes as named values on top, `$fn = 64`. Shared movements are functions of `t` in the code, `t` from 0 to 1.
- `parts`: each one with `shape`, `move` where it moves, `print` where it prints lying another way. Frame, axles and screws are parts too; what is bought gets `bought: true`.
- A pair that is meant to touch or bite goes into `may_touch`. Parts that never move against each other may touch without it.
- `steps`: 24 for a lid or a crank, 36 to 60 for gears over one or two teeth, 48 for one turn of a thread.

**Then**
Look at the picture and read `collisions`, `too_close` and `loose_pieces`. Mend all of it in ONE call: `design_id` with `changes` to the code, and `parts` for a movement that differs. Work out the new sizes on paper first; two such calls are enough as a rule. What stays open you name instead of testing on. After an error OpenSCAD reports, `design_id` with `changes` too, never the whole code again. Every later wish is one more call like that.

**Own shapes only.** No known figure or character as a moving toy or sculpture, and no logo. Say so in one sentence and offer a design of your own.

**Hand over** the film, the zip (links work 60 minutes), what to buy (screws, motor, bearing), the order of putting it together and the values to change. Say in how many positions it was tested, the smallest gap, that nothing between them was looked at, and that forces, friction, springs and bending were not calculated. The design is saved, so any later chat goes on with it. Three next steps, such as another ratio or a crank handle.

If the tool says that today's runs are used up, begin the answer with that, don't call again, and hand over the code, which also opens in OpenSCAD on a computer. Tools missing: connect them on this plugin's page.
