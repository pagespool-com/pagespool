---
name: restaurant-layout-design
description: "Use for every restaurant, café, bar, bakery, food truck or kitchen of one: tables and seats, counter, kitchen line, whether it fits, and for each change (Restaurant-Grundriss, plan de restaurant, plano de restaurante). Open it before you answer or ask: missing sizes are no reason to wait, a drawn proposal is the answer. Draws the floor plan to scale with LibreDWG as DWG, DXF and PDF, counts seats, measures ways, and builds a 3D view with Embree. Not for a menu, a website, a booking or a home kitchen."
---

# Restaurant Layout Design

The whole set in ONE call of `draw_building`, never a drawing of your own. `building`: one storey with dining room, kitchen, wash-up, store, staff and guest toilets, all furniture as items with labels, also what has no type of its own: a back bar, a bench or a pass is a `box` with `height`; `ways`. Parts, such as the sign, stand in pictures and views, not on the floor plan. `sheets`: "floor_plan"; a picture with `cut` 1.4 and `labels`; one standing in the dining room; a sheet with a section towards the counter and the street side.

**Layout**
- Kitchen with store and wash-up 35 to 40 percent of the area, a café 20. Goods in, store, prepare, cook, pass, wash: one direction, dirty dishes do not cross the food.
- A seat needs 1.2 to 1.5 m2 of the dining room. Tables 0.6 x 0.7 for two, 1.2 x 0.75 for four. A table with chairs keeps 0.55 m to the wall on its chair sides and 1.8 m to the next table edge back to back.
- Main way 1.2, between tables 0.9 with people sitting, behind the counter 1.0, cook's side 1.1. First layouts come out too narrow: plan 10 cm more. `ways` with these widths from the entrance to a point before the counter, to the farthest table and the toilets, and from the kitchen to the tables. The label of the entrance is their end.
- A table by each window; none beside the toilet door; the counter seen from the entrance with room for five who wait. A `shelf` is drawn full of books.
- Say the seats you were asked for and the seats that fit. Too few: smaller tables, a bench along the wall, seats at the window.

**Changes**
Each one, also "would it fit?", is a call with `building_id` and only `changes`: every sheet comes new, all agreeing. Never send the building again. Numbers are those of the last answer. A version to compare: `save_as_copy`. Taking it back: `undo`. Other paper: the id and `sheets`.

Look at every picture and read `look_at`. Mend what is wrong there with one more call of `changes`; what may stay you name.

The last message: plain links (60 minutes), PDF first; seats, areas of kitchen and dining room, the ways with their widths; what you assumed; health office, fire escape, air and power are for the planner and the office on site; a draft; it is saved, any later chat goes on with its name; three next steps, such as ten more seats, a bar along the window, a version with an open kitchen. No tool: connect Pagespool CAD Drawing Studio on this plugin's page.
