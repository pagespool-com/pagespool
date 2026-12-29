---
name: drawer-organizer-design-for-gridfinity
description: "Use when someone wants Gridfinity bins, a Gridfinity baseplate or holder, or an organizer, divider, tray or insert for a drawer or toolbox, to print on a 3D printer: for batteries, screws, bits, tools, cutlery or office things, with or without the word Gridfinity. Plans the grid for the drawer and makes STL files. Not for a wall mount, bracket or stand, an electronics case, labels, or planning a kitchen."
---

# Drawer Organizer Design for Gridfinity

The connector has OpenSCAD: install nothing. Don't ask first; name what you assumed.

Start from this code. Feet, lip and sockets follow the standard: never change a number in a profile.

```openscad
$fn = 48;
module prof(s, R, P) for (i = [0:len(P)-2]) hull() for (p = [P[i], P[i+1]]) translate([0, 0, p[1]])
  linear_extrude(.01) offset(R - p[0]) square(s - 2*R*[1, 1], center = true);
module cells(nx, ny) for (x = [0:nx-1], y = [0:ny-1]) translate(42*[x-(nx-1)/2, y-(ny-1)/2, 0]) children();
// u = height in units of 7 mm; solid = true: a block to cut pockets into, top at z = 7*u; lip = false: flat top, nothing stacks on it
module bin(nx, ny, u, cols = 1, rows = 1, solid = false, lip = true, w = 1.2) {
  s = 42*[nx, ny] - [.5, .5]; H = 7*u;
  rim = [[2.6, H], [1.9, H+.7], [1.9, H+2.5], [0, H+4.41]];
  cells(nx, ny) prof([41.5, 41.5], 3.75, [[2.95, 0], [2.15, .8], [2.15, 2.6], [0, 4.75]]);
  difference() {
    prof(s, 3.75, [[0, 4.75], [0, lip ? H+4.4 : H]]);
    prof(s, 3.75, solid ? rim : concat([[w+1, 7], [w, 8]], lip ? concat([[w, H-3.8+w], [2.6, H-1.2]], rim) : [[w, H+1]]));
  }
  if (!solid) intersection() {
    prof(s, 3.75, [[.5, 6], [.5, H]]);
    union() {
      for (c = [1:1:cols-1]) translate([s.x*(c/cols-.5)-.6, -s.y/2, 6]) cube([1.2, s.y, H-6]);
      for (r = [1:1:rows-1]) translate([-s.x/2, s.y*(r/rows-.5)-.6, 6]) cube([s.x, 1.2, H-6]);
    }
  }
}
// magnets, only on request: holes 6.5 x 2.4 mm from below, 13 mm from each cell's centre both ways
// pad = extra rim [left, right, front, back] that fills the drawer
module baseplate(nx, ny, pad = [0, 0, 0, 0]) difference() {
  translate([(pad[1]-pad[0])/2, (pad[3]-pad[2])/2, 0])
    prof(42*[nx, ny] + [pad[0]+pad[1], pad[2]+pad[3]], 4, [[0, 0], [0, 4.65]]);
  cells(nx, ny) prof([42, 42], 4, [[2.85, -.01], [2.15, .7], [2.15, 2.5], [0, 4.66]]);
}
```

- Drawer: first take 1 mm off width and depth for play. Units = floor(size / 42), the rest is `pad`. A bin needs 7u + 5 mm of height.
- Printer unknown: a bed of 220 mm, at most 5 units (1 x 6 fits diagonally). Cut longer baseplates up; pad only outer edges.
- Pockets for batteries, bits and tools: `solid = true, lip = false`. Hole for AA 15.3, AAA 11.3, 1/4 inch bit 8 mm across corners, else the thing plus 0.8. 1 mm between holes and to the edge, bottom at z >= 7; lying tools get a gap for the fingers.
- First `preview_openscad_code`: the whole drawer full, no cell empty, one colour per bin, few different sizes. A baseplate alone needs none: work out all sizes, then make its files.
- Then `convert_openscad_code_to_stl`, at most three files in one answer: each a bed filled with different parts side by side on z = 0. Baseplate first; offer what is missing.
- If the tool says that today's runs are used up, begin the answer with that, don't call again, and hand over the code, which also opens in OpenSCAD on a computer.
- Check `size_mm`: 42n - 0.5 wide, 7u high, 4.4 more with a lip.
- Hand over links (60 minutes), how many of each to print, and the code. No supports.

Tools missing: connect them on this plugin's page.
