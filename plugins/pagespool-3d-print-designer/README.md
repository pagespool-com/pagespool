# 3D Print Designer

Describe a part you need and get a file for your 3D printer. Claude writes the design as OpenSCAD code, has it rendered to an STL or 3MF file, and checks the picture and the measurements before it gives you the download link. It is made for functional parts such as brackets, boxes, holders and spacers, not for figures or characters.

## What you can ask

- "Design a wall bracket for a 32 mm broom handle with two holes for M4 screws, as an STL."
- "Make an open box, 60 x 40 x 25 mm on the outside with 2 mm walls."
- "I need a 12 mm long spacer for an M5 bolt, 15 mm across, as a 3MF file."

## What you get

- A picture of the part and its size in millimetres
- An STL or 3MF file to open in your slicer
- The measurements Claude assumed, and how to print the part
- The OpenSCAD code, with the measurements to change on top

Strength isn't calculated. Don't use a part where people's safety depends on it.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished part takes one run, and so does each new version; code with an error uses none. A run gets 40 seconds, and a model can be up to 25 MB. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the OpenSCAD code of your part to api.pagespool.com. The code stays in memory for the call and is gone when it ends. The picture and the model file wait in memory for 60 minutes behind a download link and are deleted then. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your code.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Models are made by [OpenSCAD](https://openscad.org/), with the libraries BOSL2 and MCAD. Pagespool is not affiliated with or endorsed by the OpenSCAD project.
