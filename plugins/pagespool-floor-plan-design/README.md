# Floor Plan Design

Describe your rooms in your own words and get a floor plan to scale, with doors, windows, furniture and dimensions. Then change it until it fits: a wider bath, the door on the other side, a second version to compare.

## What you can ask

- "Draw a floor plan for a small house of about 70 m² with two bedrooms, one of them as my office."
- "I'm redoing my bathroom, 3.1 x 2.4 m. Would a bath and a walk-in shower both fit? Show me on a plan."
- "Lay out an office of 10 x 8 m with eight desks, a glass meeting room and a small kitchen."

## What you get

- A picture of the plan in the chat
- The plan as a PDF, true to scale when it is printed at 100%
- The same plan as DWG and DXF for a CAD program, with walls, doors, windows, furniture and dimensions on layers of their own
- The size and area of every room, in meters or in feet and inches
- What Claude assumed, such as the thickness of the walls or the width of a door

To change something, say so in the chat. Claude draws the plan again with that one change, on the same sheet at the same scale as long as it fits there. To go on another day, keep the PDF and attach it in a new chat: Claude reads the sizes from it and draws the plan again.

Rooms that overlap and doors that don't fit into their wall are refused before a sheet is made. Furniture in the swing of a door is pointed out.

## What it can't do

A plan from here is a draft. Check the measurements on site, and have an architect or engineer look at walls that carry something, at building law and at escape routes, and make the drawings for a building permit.

It works from words: Pagespool can't open a DWG, a scan or a photo of a plan you already have. Each floor is a sheet of its own. It draws no roofs, no facades, no round rooms and no stairs that turn, and it gives no view in 3D. Pipes, wiring and costs are not planned.

Texts can be in Latin, Greek, Cyrillic, Chinese, Japanese and Korean letters. Arabic, Hebrew, Hindi and Thai don't work yet.

The DWG has the format of AutoCAD 2000, which later versions read. The DXF was tried in LibreCAD, QCAD and FreeCAD.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A plan takes one run, and so does a changed one. A call that is refused uses none. A plan can have up to 60 rooms, 150 doors and windows and 200 pieces of furniture. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## What the connector's tools can do

The plugin works through the connector Pagespool CAD Drawing Studio. For a floor plan Claude uses one of its tools, `draw_floor_plan`. Once you are connected, Claude can use the other five as well:

- `draw_floor_plan` draws a floor plan, and `draw_technical_drawing` draws a part or another flat drawing. Neither saves anything in your account.
- `draw_building` draws a whole building and saves it in your account. A later change replaces the saved building, and the version before it is kept.
- `get_building_drawings` brings the finished sheets of a building, and `open_saved_building` shows the buildings you saved. Both only read.
- `delete_saved_building` deletes one saved building and its earlier version for good. It is meant for when you ask for it.

No tool sends messages, publishes anything, makes a payment or changes who has access to something.

## Data

The plugin sends the rooms, openings, furniture and texts of the plan to api.pagespool.com. A floor plan is not saved in your account: Pagespool holds what was sent only while it draws the plan. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time.

A whole building is saved. If you ask for one and Claude uses `draw_building`, Pagespool keeps its measures and texts in your account, with one earlier version, so that you can go on later: for 7 days after the last drawing, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete it and it is deleted at once. The finished files of a building are deleted after 24 hours.

Usage records say which tool was called, when and how the call ended. They don't contain a drawing or its texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The plans are written with [ezdxf](https://ezdxf.mozman.at/) (MIT) and turned into DWG by [LibreDWG](https://www.gnu.org/software/libredwg/) (GPL), two open-source programs. Pagespool is not affiliated with either project.

## Trademarks

DWG is the native file format of AutoCAD. Autodesk, AutoCAD and DWG are trademarks of Autodesk, Inc. The other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by Autodesk or any of them.
