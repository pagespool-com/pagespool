# CAD Drawing Design

Describe a plate, a sign, a gasket or a piece of furniture and get a drawing to scale with its dimensions, and a separate DXF with only the cut lines for a laser, a plasma or water jet cutter or a CNC router.

## What you can ask

- "Draw a base plate of 200 x 200 x 10 mm with four 14 mm holes and a 60 mm hole in the middle, with all dimensions."
- "Make a DXF for a laser-cut steel sign that says MILLER RANCH, 48 x 20 inches, with two holes to hang it."
- "Draw a shelf for a niche 92 cm wide, 210 cm high and 30 cm deep, with dimensions and a list of the boards."

## What you get

- A picture of the drawing in the chat
- The drawing as a PDF, true to scale when it is printed at 100%
- The same drawing as DWG and DXF for a CAD program, with edges, hidden edges, center lines, texts and dimensions on layers of their own
- For a cutting machine a second DXF in real size with only the lines to cut and to engrave. Every outline is checked for gaps.
- What Claude assumed, such as the size of a screw hole

To change something, say so in the chat. Claude draws it again with that one change, on the same sheet at the same scale as long as it fits there. To go on another day, keep the PDF and attach it in a new chat: Claude reads the sizes from it and draws it again. Measurements can be in millimeters, centimeters, meters, inches or feet and inches.

## What it can't do

Strength is not calculated, and nobody at a workshop has checked the drawing. Compare the dimensions with your part before you have it made. No part drawn with this plugin has been cut yet.

The cut file has the exact size of the piece. It allows for no width of the cut and no bending, and it holds no speeds, no power and no G-code. Your shop sets those.

It draws flat drawings, no 3D models and no STEP files. It works from words: Pagespool can't open a DWG or DXF you already have, and it doesn't trace pictures. Arabic, Hebrew, Hindi and Thai letters don't work yet.

The DWG has the format of AutoCAD 2000, which later versions read. The DXF was tried in LibreCAD, QCAD and FreeCAD.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A drawing takes one run, and so does a changed one. A call that is refused uses none. A drawing can have up to eight views with 500 shapes each, and 2,000 shapes in all. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the shapes, dimensions and texts of the drawing to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the drawing or its texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The drawings are written with [ezdxf](https://ezdxf.mozman.at/) (MIT) and turned into DWG by [LibreDWG](https://www.gnu.org/software/libredwg/) (GPL), two open-source programs. Pagespool is not affiliated with either project.

## Trademarks

DWG is the native file format of AutoCAD. Autodesk, AutoCAD and DWG are trademarks of Autodesk, Inc. The other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by Autodesk or any of them.
