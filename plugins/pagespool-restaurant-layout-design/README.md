# Restaurant Layout Design

Describe the room you have and what you want to serve, and get a layout to scale: tables, counter, kitchen, store and toilets, with the seats counted and the ways between them measured. Then move things around until it works.

## What you can ask

- "Lay out a café of 9 x 6 m with a counter, a small kitchen and as many seats as fit."
- "My restaurant is 12 x 8 m with the entrance on the short side. I want 40 seats, an open kitchen and two toilets."
- "Design a small bar with eight stools at the counter and four high tables, 45 m²."

## What you get

- A 3D picture of the place cut open, with room names, and one as a guest sees it
- The floor plan with tables, chairs, counter, kitchen and dimensions
- The number of seats, the area of every room, and how wide each way is at its narrowest point
- What stands in the way, such as a chair against a wall or a door that opens onto a table
- All sheets in one PDF, true to scale when it is printed at 100%, and as DWG and DXF with layers for the builder

To change something, say so in the chat: ten more seats, the bar along the window, a wider way to the toilets. Claude sends only the change, and plan, pictures and numbers come new. A second version can stand beside the first. The layout stays saved, so you can go on in another chat.

## What it can't do

The layout is a draft. It measures ways and counts seats. It doesn't know the rules for escape routes, hygiene, accessibility or noise where you are, and it doesn't say that a layout meets them. Those questions go to your planner and the office on site, and so do ventilation, gas, water and power.

It works from words: Pagespool can't open a DWG, a scan or a photo of the plan you were given, so tell Claude the sizes. The 3D pictures are simple and clear, no photos. Costs and equipment brands are not part of it.

Texts can be in Latin, Greek, Cyrillic, Chinese, Japanese and Korean letters. Arabic, Hebrew, Hindi and Thai don't work yet.

The DWG has the format of AutoCAD 2000, which later versions read. The DXF was tried in LibreCAD, QCAD and FreeCAD.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A layout with its plan and pictures is one run, however many sheets and pictures it has, and so is a changed one. The same sheets on other paper or at another scale use none, but one run has to be left for the call. A call that is refused uses none either. One call makes up to 10 sheets and pictures. An account has room for 50 saved buildings. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the measurements, rooms, furniture and texts of your layout to api.pagespool.com. Pagespool saves them in your account, with one earlier version, so that you can go on later: for 7 days after the last drawing, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete it and it is deleted at once. The finished files are deleted after 24 hours. A download link works for 60 minutes, and anyone who has it can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your drawing or its texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The drawings are written with [ezdxf](https://ezdxf.mozman.at/) (MIT) and turned into DWG by [LibreDWG](https://www.gnu.org/software/libredwg/) (GPL). [Embree](https://github.com/RenderKit/embree) (Apache-2.0), called through [embreex](https://github.com/trimesh/embreex) (BSD-2-Clause), works out the light in the 3D pictures and which edges are visible in an elevation. All four are open-source programs, and Pagespool is not affiliated with any of them.

## Trademarks

DWG is the native file format of AutoCAD. Autodesk, AutoCAD and DWG are trademarks of Autodesk, Inc. The other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by Autodesk or any of them.
