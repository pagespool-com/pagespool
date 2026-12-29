# Drawer Organizer Design for Gridfinity

Say how big your drawer is and what goes in, and get the bins, baseplates and tool holders for your 3D printer. They have the measurements of Gridfinity, the open system of 42 mm squares, so they go together with other Gridfinity parts.

## What you can ask

- "Make Gridfinity bins for my AA and AAA batteries."
- "Make a Gridfinity baseplate for a drawer of 400 x 300 mm. My printer's bed is 256 mm."
- "Design a 3D printed organizer for my kitchen drawer, 45 x 38 cm and 7 cm deep."

## What you get

- A picture of the planned drawer
- STL files with the bins and the baseplate, lying the way they print
- How many of each part to print
- The OpenSCAD code, with the sizes to change

## What it can't do

The feet, the stacking lip and the sockets of the baseplate follow the standard's measurements. They were measured in the finished files. None of the parts has been printed yet, so print one small bin first and try it.

Measure the inside of your drawer yourself, at the bottom, where it is often narrower. A big drawer takes several files, because each file holds what fits on your printer's bed.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each picture takes one run and so does each file, so a pair of bins usually takes two and a whole drawer several; code with an error uses none. A run gets 40 seconds, and a model can be up to 25 MB. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the OpenSCAD code of your part to api.pagespool.com. The code stays in memory for the call and is gone when it ends. The picture and the model file wait in memory for 60 minutes behind a download link and are deleted then. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your code.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Models are made by [OpenSCAD](https://openscad.org/), with the libraries BOSL2 and MCAD. Pagespool is not affiliated with or endorsed by the OpenSCAD project.

## Names

Gridfinity was designed by Zack Freedman, who released it under the MIT license. Pagespool is not affiliated with or endorsed by him.
