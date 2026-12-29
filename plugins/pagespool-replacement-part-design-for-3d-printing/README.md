# Replacement Part Design for 3D Printing

Say what broke, and get a new one for your 3D printer. Claude designs a first version at once, tells you which measurements decide whether it fits, and changes the file when you send them.

## What you can ask

- "The knob on my washing machine broke. Make a new one for a 6 mm shaft with a flat side."
- "Replace a broken plastic gear: 24 teeth, 26 mm outside diameter, 5 mm shaft, 8 mm thick."
- "Make a new battery cover for my remote control, 62 x 38 mm."

## What you get

- A picture of the new part, also from the side that has to fit
- An STL or 3MF file to open in your slicer
- A short list of what to measure on the old part, and how
- The OpenSCAD code, with those measurements on top

## What it can't do

Claude doesn't have the maker's drawings. Until you measure, the sizes are the usual ones for such a part. The parts of this plugin's tests were checked as files and pictures. None of them has been printed yet.

Strength and heat aren't calculated. Don't use a printed part for brakes, steering, gas, mains voltage, food contact, lifting or anything else people's safety depends on.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each picture takes one run and so does each file, so a part usually takes two or three; code with an error uses none. A run gets 40 seconds, and a model can be up to 25 MB. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the OpenSCAD code of your part to api.pagespool.com. The code stays in memory for the call and is gone when it ends. The picture and the model file wait in memory for 60 minutes behind a download link and are deleted then. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your code.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Models are made by [OpenSCAD](https://openscad.org/), with the libraries BOSL2 and MCAD. Pagespool is not affiliated with or endorsed by the OpenSCAD project.
