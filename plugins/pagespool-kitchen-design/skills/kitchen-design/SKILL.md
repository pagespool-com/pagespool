---
name: kitchen-design
description: "Use for every kitchen: new layout, cabinets, island, worktop, whether it fits, what it needs, and for each change (Küchenplanung, plan de cuisine, diseño de cocina). Open it before you answer or ask: missing sizes are no reason to wait, a drawn proposal is the answer. Builds the kitchen in 3D from its measures with Embree and draws elevations and plan with LibreDWG as DWG, DXF and PDF, with a parts list. Not for a whole house, a restaurant, recipes or a photo of a kitchen."
---

# Kitchen Design

The whole set in ONE call of `draw_building`, never a drawing of your own. `building`: one storey with the kitchen as its room, windows, doors and table; every cabinet a part `cabinet` of its own, named as a fitter would (Sink 80, Drawers 60). `sheets`, the views with `label_parts`: a sheet with the "plan" cut at 2.3; one with a section before each wall that has cabinets, cut close to them, or the table hides them; a picture with `cut` 2.2; one standing in the room. "floor_plan" shows no cabinets.

**Parts**
- The front of a cabinet looks south at `turn` 0. For the east wall turn 270, for the west wall 90, for the south wall 180. It turns about its middle: against an east wall at X its x is X minus half of width plus depth.
- `fronts` is one word a cabinet: a tall one with an oven is three, one on the other. Base 0.6 deep, 0.91 high with plinth and worktop in it; wall units 0.35 deep, foot at 1.46; tall ones 2.1, without worktop.
- Sink and hob are thin parts, 1 cm high, on the worktop, never cabinets of their own; the dishwasher and the hood are parts too.

**Layout**
- Widths of 30, 40, 45, 50, 60, 80, 90, 100 cm (US 9 to 36 in, steps of 3), a filler of 3 to 5 cm at walls and in corners. In every row the widths add up to the wall.
- Fridge, sink, hob in this order, each pair 1.2 to 2.7 m apart; 0.8 m of worktop between sink and hob; dishwasher beside the sink; hob not under a window.
- 1.05 m of floor before cabinets, 1.2 between two rows. An island only from a room of 3.6 m. `ways` from the door to sink, hob and fridge.
- No door or drawer against another, corners with a filler.

**Changes**
Each one, also "would it fit?", is a call with `building_id` and only `changes`: every sheet comes new, all agreeing. Never send the building again. Numbers are those of the last answer. A version to compare: `save_as_copy`. Taking it back: `undo`. Other paper: the id and `sheets`.

Look at every picture and read `look_at`. Mend what is wrong there with one more call of `changes`; what may stay you name.

The last message: plain links (60 minutes), PDF first; width of every cabinet from left to right, one line a wall; what you assumed; measure the finished walls before ordering, connections are for the plumber and electrician; a draft; it is saved, any later chat goes on with its name; three next steps, such as an island or a table, darker fronts, a version to compare. No tool: connect Pagespool CAD Drawing Studio on this plugin's page.
