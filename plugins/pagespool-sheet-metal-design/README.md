# Sheet Metal Design

Describe a bracket, enclosure, tray or channel, and Claude folds it, unfolds it and gives you the flat pattern as a DXF for a laser cutter. You see the folded part before you cut anything, and you get the order in which a press brake can make the bends.

## What you can ask

- "Design an aluminum chassis for a small amplifier, 220 x 160 x 60 mm, with vents in the floor and a hole for the power socket."
- "What is the flat length of a U channel with outside sizes of 50, 80 and 50 mm in 2 mm steel, inside radius 2 mm?"
- "I need a bracket for a light bar, 12 in wide, from 1/8 in steel. An online service will cut and bend it."

## What you get

- The flat pattern as a DXF at full size, with the cuts and the bend lines on layers of their own
- A drawing as a PDF: the folded part, the bend table, and the flat sheet to scale
- The folded part as STEP and STL, and pictures of both in the chat
- The bend allowance with its formula, the inside radius and the K factor it was worked out with
- Where corners or lips stand in each other, and holes that sit too near to a bend

Sizes are outside sizes, in millimeters or inches. If your shop has told you its inside radius and K factor, say so. Without them Claude takes an inside radius of one thickness and a K factor from a common chart, and the answer says that it did.

To change something, say so in the chat: a longer flange, another hole, a second lip. Claude sends only the change. The part stays saved, so you can go on in another chat.

## What it can't do

The flat length depends on the tools that bend the sheet, so have a test piece bent before you cut the real one. The formula was compared with eleven worked examples that others have published, and it agrees with them. No part made with this plugin has been bent yet.

The order of the bends is checked against the usual shapes of punches and dies. Your shop's tools may differ, and it decides. When no order works, as with a deep and narrow channel, you still get the files, and the answer says so at once.

Strength is not calculated. Bends are straight: rolled cones, deep drawing, welds and threads are not part of it. It takes no files, so it can't unfold a STEP file you already have.

FreeCAD makes the STEP file. When it is busy, the answer comes without the STEP file and says so; everything else is there.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished part takes one run, and so does each change. A part that can't be made as described takes none. A part can have up to 14 flanges and 300 holes, in sheet from 0.3 to 12 mm. An account keeps its newest 50 parts. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the title, the sizes and the material of your part to api.pagespool.com. Pagespool saves them in your account, so that you can go on later: for 7 days after the last use, or, with Pro, for as long as you have the plan and 30 days after it ends. The finished files wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the call and the files were, without the title or a size of the part.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The STEP file is made with [FreeCAD](https://www.freecad.org/) (LGPL). The part is folded and unfolded with [Shapely](https://shapely.readthedocs.io/) (BSD-3-Clause) and [Manifold](https://github.com/elalish/manifold) (Apache-2.0), and the DXF is written with [ezdxf](https://ezdxf.mozman.at/) (MIT). All of them are open-source programs.

## Trademarks

FreeCAD is a trademark of its owner. Pagespool is not affiliated with or endorsed by the FreeCAD project or any of the others.
