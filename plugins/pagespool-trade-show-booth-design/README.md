# Trade Show Booth Design

Tell Claude the size of your stand and what you show there, and see it in 3D with your name on the wall, the counter, the screen and people for scale. Then hand the drawings with dimensions to whoever builds it.

## What you can ask

- "Design a 6 x 3 m trade show booth with a counter, a screen and our name Solara on the back wall."
- "We have a 10 x 10 ft corner booth. Two demo tables, a small storage room, and it should look open."
- "Design a market stall of 3 x 2 m for honey and candles, with a roof and shelves."

## What you get

- 3D pictures of the stand, one of them as a visitor sees it from the aisle
- A plan from above and the front with dimensions and the names of the parts
- A list of the parts with their sizes, for the builder and for the transport
- How wide the ways are, and what sticks out of the area you booked
- All sheets in one PDF, true to scale when it is printed at 100%, and as DWG and DXF with layers

To change something, say so in the chat: a second counter, the wall in another color, the same stand for a corner. Claude sends only the change, and all drawings and pictures come new. A second version can stand beside the first. The stand stays saved, so you can go on in another chat, for the next fair too.

## What it can't do

The drawings are a design, not an offer: Pagespool rents and builds no stands and knows no prices. Nothing checks whether a wall stands safely or what the organizer allows for height, fire protection and power. Ask the organizer and the builder before you order.

It works from words: your logo can't be loaded as a picture. Names and sentences stand on the walls in one plain typeface. The 3D pictures are simple and clear, no photos.

Texts can be in Latin, Greek, Cyrillic, Chinese, Japanese and Korean letters. Arabic, Hebrew, Hindi and Thai don't work yet.

The DWG has the format of AutoCAD 2000, which later versions read. The DXF was tried in LibreCAD, QCAD and FreeCAD.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A stand with its drawings and pictures is one run, however many sheets and pictures it has, and so is a changed one. The same sheets on other paper or at another scale use none, but one run has to be left for the call. A call that is refused uses none either. One call makes up to 10 sheets and pictures. An account has room for 50 saved buildings. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the measurements, parts, colors and texts of your stand to api.pagespool.com. Pagespool saves them in your account, with one earlier version, so that you can go on later: for 7 days after the last drawing, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete it and it is deleted at once. The finished files are deleted after 24 hours. A download link works for 60 minutes, and anyone who has it can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your drawing or its texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The drawings are written with [ezdxf](https://ezdxf.mozman.at/) (MIT) and turned into DWG by [LibreDWG](https://www.gnu.org/software/libredwg/) (GPL). [Embree](https://github.com/RenderKit/embree) (Apache-2.0), called through [embreex](https://github.com/trimesh/embreex) (BSD-2-Clause), works out the light in the 3D pictures and which edges are visible in an elevation. All four are open-source programs, and Pagespool is not affiliated with any of them.

## Trademarks

DWG is the native file format of AutoCAD. Autodesk, AutoCAD and DWG are trademarks of Autodesk, Inc. The other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by Autodesk or any of them.
