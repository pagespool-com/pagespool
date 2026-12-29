# STEP File & CNC Part Design

Describe a milled or turned part, and Claude designs it in FreeCAD on Pagespool's server and gives you the STEP file and a drawing with its holes, threads and fits for the machine shop.

## What you can ask

- "Design a mounting plate for a NEMA 23 stepper motor in 10 mm aluminium. I want to have it CNC milled."
- "I need a STEP file of a shaft coupler from 8 mm to 10 mm with set screws."
- "Design a pillow block for a 6204 bearing in aluminium. I'll send it to an online machining service."

## What you get

- A STEP file for the machine shop or your own CAD program
- A drawing as a PDF with every hole, its thread and depth, the fits, the material and a general tolerance
- The FreeCAD project (.FCStd), to go on with the part in your own FreeCAD, and an STL
- The size and the volume of the part, and the measurements Claude assumed

Inside corners get a radius a milling tool can reach, and holes the usual size for their screw or thread. To change a measurement later, ask in the same chat.

## What it can't do

Strength is not calculated. Threads are not modelled in the STEP file: the hole has the size for the tap, and the thread stands on the drawing, so send both to the shop. The tolerances are a proposal, and nobody at a machine shop has checked them. Claude draws the sheet separately from the STEP file, so compare the measurements of both.

It makes no G-code and no milling program, and it doesn't work out feeds and speeds or a price. It takes no files, so it can't start from a STEP file you already have.

STEP files made here were opened in FreeCAD and in BRL-CAD, which read the same size. Other CAD programs haven't been tried, and no part made with this plugin has been milled yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished part takes one run, and so does each new version. A script that fails takes none. Each file can be up to 25 MB. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the FreeCAD script of your part and its title to api.pagespool.com. FreeCAD runs the script without a network, and the files of the run are deleted when the call ends. The finished files wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the script and the files were, without the title or a word of the script.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The parts are made with [FreeCAD](https://www.freecad.org/), an open-source CAD program (LGPL).

## Trademarks

FreeCAD is a trademark of its owner. The other product names here are trademarks of their owners too. Pagespool is not affiliated with or endorsed by the FreeCAD project or any of them.
