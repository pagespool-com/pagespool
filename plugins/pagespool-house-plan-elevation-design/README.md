# House Plan & Elevation Design

Describe a house, a cabin, a garage or an extension and get the whole set of drawings: a floor plan of every storey, all four elevations, sections and 3D pictures. They all come from the same house, so a window that moves in the plan has moved in the elevation too.

## What you can ask

- "Draw all four elevations and a section for a two-storey house of 10 x 9 m with a gable roof."
- "Make a complete set of plans for a cabin of 60 m² with a sleeping loft and a covered porch."
- "We are taking out the wall between kitchen and living room and adding a glass extension of 4 x 5 m. Show old and new walls, and the garden side."

## What you get

- 3D pictures of the house from outside, cut open with room names, and from inside
- A floor plan of every storey with dimensions, room areas, doors, windows and furniture
- Elevations with heights, and sections with the ceilings, the stairs and the roof
- For a renovation, a plan that shows which walls stay, go and come
- All sheets in one PDF, true to scale when it is printed at 100%, and as DWG and DXF with layers
- A 3D model as a .glb file if you ask for one

To change something, say so in the chat: larger windows, a flat roof, the kitchen on the garden side. Claude sends only the change, and the whole set comes new. A variant can stand beside the first house, and the last change can be taken back. The house stays saved, so you can go on in another chat.

## What it can't do

The drawings are a draft. Nothing checks whether a beam, a wall or a roof carries its load, how the house is insulated, or what the building law asks for where you live. Check the measurements on site, and have an architect or engineer make the drawings for a building permit.

It works from words: Pagespool can't open a DWG, a scan or a photo of a plan you already have. Walls are straight and roofs are flat, shed, gable or hip roofs; dormers, round walls and stairs that turn are not drawn. Pipes, wiring and costs are not planned. The 3D pictures are simple and clear, no photos.

Texts can be in Latin, Greek, Cyrillic, Chinese, Japanese and Korean letters. Arabic, Hebrew, Hindi and Thai don't work yet.

The DWG has the format of AutoCAD 2000, which later versions read. The DXF was tried in LibreCAD, QCAD and FreeCAD.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A set is one run, however many sheets and pictures it has, and so is a changed one. The same sheets on other paper or at another scale use none, but one run has to be left for the call. A call that is refused uses none either. One call makes up to 10 sheets and pictures. An account has room for 50 saved buildings. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the measurements, rooms, materials and texts of your house to api.pagespool.com. Pagespool saves them in your account, with one earlier version, so that you can go on later: for 7 days after the last drawing, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete it and it is deleted at once. The finished files are deleted after 24 hours. A download link works for 60 minutes, and anyone who has it can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your drawing or its texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The drawings are written with [ezdxf](https://ezdxf.mozman.at/) (MIT) and turned into DWG by [LibreDWG](https://www.gnu.org/software/libredwg/) (GPL). [Embree](https://github.com/RenderKit/embree) (Apache-2.0), called through [embreex](https://github.com/trimesh/embreex) (BSD-2-Clause), works out the light in the 3D pictures and which edges are visible in an elevation. All four are open-source programs, and Pagespool is not affiliated with any of them.

## Trademarks

DWG is the native file format of AutoCAD. Autodesk, AutoCAD and DWG are trademarks of Autodesk, Inc. The other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by Autodesk or any of them.
