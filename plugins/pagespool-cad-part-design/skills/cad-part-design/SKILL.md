---
name: cad-part-design
description: "Use when someone wants a mechanical part designed in CAD: a STEP file, a part with exact measurements for a machine shop, CNC or their own CAD program, or anything made or fixed in FreeCAD, with or without a macro. Not for a simple object that only goes to a 3D printer, OpenSCAD code, a sculpted figure, a circuit board or a house plan."
---

# CAD Part Design

Never download or install FreeCAD or another CAD library: the connector has FreeCAD.

1. Missing a measurement the part can't work without, such as a hole spacing? Use the standard value of the named product and say so. Ask only when there is none.
2. Write one script with named measurements at the top. Sketches and Part Design where the person will edit the part, plain solids where they won't. Fillets and chamfers last.
3. Go straight to `make_cad_part_with_freecad`.
4. Look at the picture and compare `size_mm` with the request. `valid` must be true. A failed step is named: correct it and run again.
5. The sheet shows views with outer dimensions only. For a workshop drawing add your own with every dimension, and give the STEP file with it.
6. Hand over the links, the assumptions, and the measurements that can be changed.

Later changes: the same script with the new values. Say that strength is not calculated.
