---
name: trade-show-booth-design
description: "Use for every trade show booth, exhibition stand, fair stand, pop-up stand or market stall: layout, walls, counter, lettering, whether it fits, drawings for the builder, and for each change (Messestand, stand d'exposition, stand de feria). Open it before you answer or ask: missing sizes are no reason to wait, a drawn proposal is the answer. Builds it in 3D with Embree and draws plan and elevations with LibreDWG as DWG, DXF and PDF. Not for a whole event hall, a website, a flyer or a photo."
---

# Trade Show Booth Design

The whole set in ONE call of `draw_building`, never a drawing of your own. `building`: no storeys; `space` is the area with the height allowed, 0, 0 its left front corner, the aisle at the south; `ground` "none"; a carpet as a thin `loose` box; walls, counter, screen, table and people as parts; `ways`. `sheets`: views with `label_parts`, "plan" and "south", people in `hide`; a picture from a front corner; one as a visitor in the aisle sees it (`eye` 3 m before the stand, 1.6 high, `look_at` its middle).

**Layout**
- Sizes: 10 x 10 ft with walls of 8 ft, or 3 x 3 and 6 x 3 m with 2.5 m. Which sides are open (one, two, three, all) decides everything: ask it back only at the end, assume one.
- From far the name: `text` on the back wall in letters of 25 cm and more, their foot above 1.9 m, so that it is read over the people. From the aisle one sentence; at the counter the thing itself. Say what stands on it, never invent a slogan.
- A counter of 1 to 1.5 m at the side, never across the front; the aisle side open for half its width at least; 1 m to walk: `ways` from the aisle to counter, screen and storage. 40 percent of the floor free.
- Storage behind a wall of 1 x 1 m from 9 m2 on. Two or three people as `person`, so that the size is felt.
- What is carried by hand or in a car: parts under 2.4 m, with `weight` if the person gave it.

**Changes**
Each one, also "would it fit?", is a call with `building_id` and only `changes`: every sheet comes new, all agreeing. Never send the building again. Numbers are those of the last answer. A version to compare: `save_as_copy`. Taking it back: `undo`. Other paper: the id and `sheets`.

Look at every picture and read `look_at`. Mend what is wrong there with one more call of `changes`; what may stay you name.

The last message: plain links (60 minutes), PDF first; the size, what stands where, parts with their sizes; what you assumed; the organizer's rules on height, fire and power, and the builder's word on what stands safely, come first; a draft; it is saved, any later chat goes on with its name; three next steps, such as a meeting table, a lighter version that fits into a van, the same stand for a corner. No tool: connect Pagespool CAD Drawing Studio on this plugin's page.
