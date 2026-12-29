# CAD Part Design

Describe a part, and Claude designs it in FreeCAD on Pagespool's server and gives you a STEP file and the FreeCAD project. It is made for mechanical parts with exact measurements, such as brackets, flanges, shafts and enclosures.

## What you can ask

- "Design a bracket that holds an MG996R servo on a 2020 aluminium extrusion."
- "I need a STEP file of a flange: 120 mm outside, 50 mm bore, 6 holes for M10 on a 90 mm circle."
- "Make a FreeCAD project of an enclosure for a Raspberry Pi 5 with a screw-on lid. I want to change the wall thickness myself."

## What you get

- A STEP file for your CAD program or a machine shop
- The FreeCAD project (.FCStd), to go on with the part in your own FreeCAD
- An STL for a 3D printer
- A sheet with the front, top and right view, the hidden edges and the outer dimensions, as a picture in the chat and as a PDF
- The size and the volume of each part, and the measurements Claude assumed

To change a measurement later, ask in the same chat, and Claude makes the files again. If you have a FreeCAD script or macro that stops with an error, paste it, and Claude can run it and correct it.

## What it can't do

Strength is not calculated. The sheet of views shows the outer dimensions, but no hole sizes and no tolerances, so it is no workshop drawing. Assemblies with moving joints, simulations and milling programs are not part of it.

It doesn't work inside your own FreeCAD, and Claude doesn't see or change what is open on your computer. It takes no files, so it can't start from a STEP file you already have.

STEP files made here were opened in FreeCAD and in BRL-CAD, which read the same size. Other CAD programs haven't been tried.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished part takes one run, and so does each new version. A script that fails takes none. Each file can be up to 25 MB. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the FreeCAD script of your part and its title to api.pagespool.com. FreeCAD runs the script without a network, and the files of the run are deleted when the call ends. The finished files wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the script and the files were, without the title or a word of the script.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The parts are made with [FreeCAD](https://www.freecad.org/), an open-source CAD program (LGPL).

## Trademarks

FreeCAD is a trademark of its owner. The other product names here are trademarks of their owners too. Pagespool is not affiliated with or endorsed by the FreeCAD project or any of them.
