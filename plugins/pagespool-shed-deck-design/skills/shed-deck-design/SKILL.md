---
name: shed-deck-design
description: "Use for every shed, deck, pergola, carport, gazebo, fence, greenhouse, chicken coop, sauna or porch of timber somebody wants to build: design, plans, what wood to buy, how to cut it, and for each change (Gartenhaus, abri de jardin, caseta de jardín). Open it before you answer or ask: missing sizes are no reason to wait, a drawn proposal is the answer. Builds it beam by beam in 3D with Embree, works out the lengths to buy, and draws it with LibreDWG as PDF, DWG and DXF. Not for furniture, a brick house or proof that it holds."
---

# Shed & Deck Design

The whole set in ONE call of `draw_building`, never a drawing of your own. `building`: no storeys; every post, joist, stud, rafter and board a part, rows with `repeat`, sloping ones as `beam` from point to point, the skin as thin boxes, one for each side and named Skin; a `roof` with `over` and `z`; `stock` with the lengths sold there for every kind of timber. `sheets`: a picture; the same with skin, doors and "roof" in `hide`, which shows the frame; views with front, side, plan and a section; views of the bare frame, without `label_parts`: names do not fit on studs.

**Building**
- Timber as sold: 45 x 95, 45 x 145, 45 x 195, posts 95 x 95, boards 28 x 120 or 28 x 145 (US 2x4 is 1.5 x 3.5 in, 2x6 5.5, 2x8 7.25, 4x4 3.5, deck boards 5.5; lengths of 8, 10, 12, 16 ft). Plan the size so that boards need few cuts.
- Joists and studs every 40 to 60 cm (16 to 24 in), a double one beside a door; deck boards 5 mm apart, 2 cm between house and deck, feet off the ground. Roof with 5 degrees at least, sheet metal; 25 for shingles. Eaves 25 cm over the wall.
- A lean-to roof: `z` is its underside at the low eave, so the wall on the high side is higher by the depth times the tangent of the pitch, its studs too. At the sides thin `loose` boards, one on the other and each shorter, close the wedge. Rafters as `beam` below it. No gap between wall and roof in the picture.
- Door 0.8 x 1.9 in a shed. Steps 17 cm high, 28 deep; a rail from 60 cm of height on.
- Beams meet, they do not stand in each other: `z` of the next is `z` plus height of the one below. A notch is meant and named.
- A pergola or a place to sit: `place` and `sun_hours` count the hours of sun; a picture with `sun` shows the shadow.

**Changes**
Each one, also "would it fit?", is a call with `building_id` and only `changes`: every sheet comes new, all agreeing. Never send the building again. Numbers are those of the last answer. A version to compare: `save_as_copy`. Taking it back: `undo`. Other paper: the id and `sheets`.

Look at every picture and read `look_at`. Mend what is wrong there with one more call of `changes`; what may stay you name.

The last message: plain links (60 minutes), PDF first; size, lengths to buy for each timber, screws and feet in words; what you assumed; sizes of the timber are usual ones, not calculated: snow, wind and heights over 60 cm go before somebody who can; ask the office from which size on it needs a permit; a draft; it is saved, any later chat goes on with its name; three next steps, such as a wider door, a smaller version from fewer boards, the order of building. No tool: connect Pagespool CAD Drawing Studio on this plugin's page.
