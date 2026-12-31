# Shed & Deck Design

Describe the shed, deck, pergola or carport you want to build and get it in 3D, post by post and board by board. You see the finished thing and its frame, get drawings with dimensions, and a list of how many boards of which length to buy and how to cut them.

## What you can ask

- "Design a 10 x 12 ft shed with a lean-to roof and a double door, and tell me what lumber to buy."
- "I want a deck of 4 x 3 m behind the house, 40 cm above the lawn, with two steps."
- "Plan a pergola of 3 x 3 m against the south wall. How many hours of shade will the table get in July?"

## What you get

- 3D pictures of the finished building and of the bare frame
- Front, side, plan and section with dimensions, and the bare frame with dimensions
- How many boards or beams of which length to buy, and how to cut them
- Hours of sun or shade, if you say where you are
- Where two parts stand in each other
- All sheets in one PDF, true to scale when it is printed at 100%, and as DWG and DXF with layers

To change something, say so in the chat: a wider door, boards of another length, 50 cm more depth. Claude sends only the change, and drawings, pictures and the lumber list come new. A second version can stand beside the first. The design stays saved, so you can go on in another chat.

## What it can't do

Nothing here is calculated for strength. The timber has usual sizes, and nobody has checked them against snow, wind, the ground or the people on a deck. Ask a carpenter or an engineer before you build a roof, anything higher than 60 cm above the ground, or anything that people stand on or sit under. Ask your building office from which size on you need a permit.

Screws, brackets and foundations are named in words and are not drawn. The lumber list counts what is in the model, without spare boards. It works from words: Pagespool can't open a photo or a plan you already have. The 3D pictures are simple and clear, no photos.

Texts can be in Latin, Greek, Cyrillic, Chinese, Japanese and Korean letters. Arabic, Hebrew, Hindi and Thai don't work yet.

The DWG has the format of AutoCAD 2000, which later versions read. The DXF was tried in LibreCAD, QCAD and FreeCAD.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A design with its drawings and pictures is one run, however many sheets and pictures it has, and so is a changed one. The same sheets on other paper or at another scale use none, but one run has to be left for the call. A call that is refused uses none either. One call makes up to 10 sheets and pictures. An account has room for 50 saved buildings. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the measurements, parts, materials and texts of your design to api.pagespool.com. Pagespool saves them in your account, with one earlier version, so that you can go on later: for 7 days after the last drawing, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete it and it is deleted at once. The finished files are deleted after 24 hours. A download link works for 60 minutes, and anyone who has it can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your drawing or its texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The drawings are written with [ezdxf](https://ezdxf.mozman.at/) (MIT) and turned into DWG by [LibreDWG](https://www.gnu.org/software/libredwg/) (GPL). [Embree](https://github.com/RenderKit/embree) (Apache-2.0), called through [embreex](https://github.com/trimesh/embreex) (BSD-2-Clause), works out the light in the 3D pictures and which edges are visible in an elevation. All four are open-source programs, and Pagespool is not affiliated with any of them.

## Trademarks

DWG is the native file format of AutoCAD. Autodesk, AutoCAD and DWG are trademarks of Autodesk, Inc. The other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by Autodesk or any of them.
