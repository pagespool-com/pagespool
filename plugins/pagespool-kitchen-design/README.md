# Kitchen Design

Describe your kitchen, or just the room and what you want in it, and see it in 3D with every cabinet to size. You also get a drawing of each wall with dimensions and a list of the cabinets, to take to a kitchen store or a carpenter.

## What you can ask

- "Plan a kitchen for a wall of 3.40 m with a fridge, a dishwasher and an oven at eye level."
- "My kitchen is 3.8 x 3 m with a window over the worktop. Dark green fronts, wooden top, and a table for four."
- "Would an island fit into a kitchen of 4.2 x 3.6 m? Show me with and without."

## What you get

- 3D pictures of the kitchen from above and as you see it standing in the room
- A plan and a drawing of every wall with cabinets, with their names, widths and heights
- A list of the cabinets with their sizes
- How wide the way is to the sink, the hob and the fridge
- All sheets in one PDF, true to scale when it is printed at 100%, and as DWG and DXF with layers

To change something, say so in the chat: drawers instead of doors, darker fronts, the sink under the window. Claude sends only the change, and all drawings and pictures come new. A second version can stand beside the first. The kitchen stays saved, so you can go on in another chat.

## What it can't do

The drawings are a plan, not an offer: Pagespool sells no kitchens, knows no maker's range and no prices, and names no brands. Cabinet widths are the usual ones. Measure the finished walls before you order. Water, gas, power and ventilation are for the plumber and the electrician.

It works from words: Pagespool can't open a photo, a scan or a DWG of your kitchen, so tell Claude the sizes. The 3D pictures are simple and clear, no photos. Handles, taps and appliances are drawn in one plain form.

Texts can be in Latin, Greek, Cyrillic, Chinese, Japanese and Korean letters. Arabic, Hebrew, Hindi and Thai don't work yet.

The DWG has the format of AutoCAD 2000, which later versions read. The DXF was tried in LibreCAD, QCAD and FreeCAD.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A kitchen with its drawings and pictures is one run, however many sheets and pictures it has, and so is a changed one. The same sheets on other paper or at another scale use none, but one run has to be left for the call. A call that is refused uses none either. One call makes up to 10 sheets and pictures. An account has room for 50 saved buildings. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the measurements, cabinets, colors and texts of your kitchen to api.pagespool.com. Pagespool saves them in your account, with one earlier version, so that you can go on later: for 7 days after the last drawing, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete it and it is deleted at once. The finished files are deleted after 24 hours. A download link works for 60 minutes, and anyone who has it can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your drawing or its texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The drawings are written with [ezdxf](https://ezdxf.mozman.at/) (MIT) and turned into DWG by [LibreDWG](https://www.gnu.org/software/libredwg/) (GPL). [Embree](https://github.com/RenderKit/embree) (Apache-2.0), called through [embreex](https://github.com/trimesh/embreex) (BSD-2-Clause), works out the light in the 3D pictures and which edges are visible in an elevation. All four are open-source programs, and Pagespool is not affiliated with any of them.

## Trademarks

DWG is the native file format of AutoCAD. Autodesk, AutoCAD and DWG are trademarks of Autodesk, Inc. The other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by Autodesk or any of them.
