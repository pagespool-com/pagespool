---
name: house-plan-elevation-design
description: "Use for elevations, facades and sections of a house, cabin, garage or extension, for a complete set of house plans, for a renovation with old and new walls, and for each change of roof, windows or look (Ansichten und Schnitt, façade et coupe, fachada y corte). Open it before you answer or ask: missing sizes are no reason to wait, a drawn proposal is the answer. Builds the house once with Embree and draws every storey and side with LibreDWG as PDF, DWG and DXF. Not for a floor plan alone, a walk through the house, a game or a photo."
---

# House Plan & Elevation Design

The whole set in ONE call of `draw_building`, never a drawing of your own. `building`: every storey with rooms, openings and furniture, the roof, colors, and as parts what stands outside, such as a porch roof, a terrace, a tree. `sheets`: "floor_plan", which draws every storey; "views", the four sides; one sheet with a section through the stairs and one across the ridge; a picture from the garden or street, one with `cut` 1.2 and `labels`, one standing in the living room; "model" for a 3D file.

**Plan**
- In every row, rooms plus walls give the same width, and the outer walls of all storeys stand above each other. Stairs once, in the lower storey, 1.0 m wide and 3.6 to 4.2 long; above their top is a hall. Bath above bath or kitchen.
- Bedrooms 12 m2, single 9, hall 1.1 m wide. Living room, bedrooms and kitchen each have a window in an outer wall. Furniture in real sizes.

**Look**
- Windows of one side share one upper edge and stand above each other; two or three sizes, not seven. Kitchen sill 1.1 m, bath 1.3, else 0.9.
- Gable 35 to 45 degrees, ridge along the longer side, overhang 0.3 to 0.6; a flat roof with `parapet` 0.3. Rooms 2.5 to 2.7 high, slab 0.3.
- Two materials at most and one for the roof. An entrance one finds.
- Trees with `hide` in views and where the picture is cut.

**Renovation**
First the house as it is. Then its id with `save_as_copy`, the `changes`, `before` with the same id and a floor plan with `compare`: walls to go and new ones stand in different colors.

**Changes**
Each one, also "would it fit?", is a call with `building_id` and only `changes`: every sheet comes new, all agreeing. Never send the building again. Numbers are those of the last answer. A version to compare: `save_as_copy`. Taking it back: `undo`. Other paper: the id and `sheets`.

Look at every picture and read `look_at`. Mend what is wrong there with one more call of `changes`; what may stay you name.

The last message: plain links (60 minutes), PDF first; height of ridge and eaves, areas, what each sheet shows; what you assumed; structure, insulation and permit are for an architect; a draft; it is saved, any later chat goes on with its name; three next steps, such as larger windows to the garden, another roof, a section through the kitchen. No tool: connect Pagespool CAD Drawing Studio on this plugin's page.
