# Holder & Mount Design for 3D Printing

Say what you want to hold and where it goes, and get the part for your 3D printer: a holder, wall mount, bracket, clip, hook, stand or adapter. Claude designs it in OpenSCAD, looks at a picture of it with the object in place, and gives you the file.

## What you can ask

- "Make a wall holder for my cordless drill with two screws, as an STL."
- "I need a holder for my gamepad that goes on an 8040 aluminium extrusion, 10 cm away from it and tilted by 20 degrees."
- "Make a headphone hook for the edge of my desk. The desk top is 25 mm thick."

## What you get

- A picture of the part in use, with the object and the wall, desk or rail as simple shapes
- An STL or 3MF file to open in your slicer, already lying the way it prints
- The sizes Claude assumed, so that you can compare them with the real thing before you print
- The OpenSCAD code, with the measurements to change on top

## What it can't do

Claude takes the size of a well-known product from what is published or usual. Measure your own before you print. The parts of this plugin's tests were checked as files and pictures. None of them has been printed yet.

Strength isn't calculated. Don't use a part where people's safety depends on it. Figures and other sculpted shapes don't come out well.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each picture takes one run and so does each file, so a part usually takes two or three; code with an error uses none. A run gets 40 seconds, and a model can be up to 25 MB. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the OpenSCAD code of your part to api.pagespool.com. The code stays in memory for the call and is gone when it ends. The picture and the model file wait in memory for 60 minutes behind a download link and are deleted then. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your code.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Models are made by [OpenSCAD](https://openscad.org/), with the libraries BOSL2 and MCAD. Pagespool is not affiliated with or endorsed by the OpenSCAD project.
