# Electronics Case Design for 3D Printing

Say which board you have, and get a case for your 3D printer: a base with screw posts and openings for the ports, and a lid. Claude designs it in OpenSCAD and checks a picture with the board inside.

## What you can ask

- "Make a case for my Raspberry Pi 5, as an STL."
- "I need a case for an ESP32 board with a 0.96 inch display on the front and a hole for the USB cable."
- "Make a project box for my own board, 70 x 50 mm, with M3 holes 4 mm from the corners and USB-C on a short side."

## What you get

- A picture of the case with the board and its ports inside
- An STL or 3MF file with the base and the lid, side by side, ready for your slicer
- The screws you need, and the sizes Claude assumed
- The OpenSCAD code, with the measurements to change on top

## What it can't do

For the Raspberry Pi 3 B+, 4 B, 5, Zero 2 W and Pico, the Arduino Uno R3 and the ESP32-DevKitC V4 the plugin uses the sizes from the makers' drawings. Boards sold as "ESP32 dev board" and small displays differ from seller to seller: compare the sizes Claude names with yours before you print.

The cases of this plugin's tests were checked as files and pictures. None of them has been printed yet. The cases aren't waterproof, and heat isn't calculated. Don't use them for mains voltage.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each picture takes one run and so does each file, so a part usually takes two or three; code with an error uses none. A run gets 40 seconds, and a model can be up to 25 MB. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the OpenSCAD code of your part to api.pagespool.com. The code stays in memory for the call and is gone when it ends. The picture and the model file wait in memory for 60 minutes behind a download link and are deleted then. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your code.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Models are made by [OpenSCAD](https://openscad.org/), with the libraries BOSL2 and MCAD. Pagespool is not affiliated with or endorsed by the OpenSCAD project.

## Trademarks

Raspberry Pi, Arduino, ESP32 and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by any of them.
