# Gear & Mechanism Design

Describe something that moves, such as a gearbox, a hinged box, a crank or a kinetic sculpture, and get its parts as STL files for your 3D printer. Every part is moved against every other one before you print, to find where teeth jam or a lid catches.

## What you can ask

- "Design a planetary gearbox with a ratio of 4:1 and an outer diameter of 60 mm that I can turn by hand."
- "Make a small box with a lid on a printed hinge and a latch, and check that the lid opens to 110 degrees."
- "Design a crank that moves a little bird up and down while it turns, small enough for my desk."

## What you get

- An STL file for every part you print, each turned the way it prints, in one zip
- A picture of six positions, with every place where parts run into each other ringed in red
- A film of the movement as a GIF
- The smallest gap between moving parts in millimeters
- The OpenSCAD code, which you can open and change on your computer
- What to buy, such as screws or a motor, and the order of putting it together

To change something, say so in the chat: another ratio, thicker teeth, a longer handle. Claude sends only the change, and the whole mechanism is tested again. The design stays saved, so you can go on in another chat.

## What it can't do

The parts are rigid in the test. Bending, springs, weight and friction are not calculated, so nothing here says whether a snap holds, a tooth breaks or a motor is strong enough. The test looks at up to 61 positions and at nothing between them. How exactly your printer prints is not known either: print one pair of gears first to try the gap.

It doesn't make known figures or characters move; it offers a design of its own instead.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A test of the whole design is one run, however many parts it has, and so is each changed version. The same design tested again uses none, but one run has to be left for the call. A design that OpenSCAD can't make uses none either. One test takes up to 24 parts in up to 61 positions, and up to 4 minutes. An account has room for 50 saved designs. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the OpenSCAD code of your design, the names of its parts and their movements to api.pagespool.com. Pagespool saves them in your account, so that you can go on later: for 7 days after the last test, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete the design and it is deleted at once. The picture, the film and the STL files are deleted after 24 hours. A download link works for 60 minutes, and anyone who has it can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your design.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The parts are made by [OpenSCAD](https://openscad.org/) (GPL-2.0-or-later) with the library [BOSL2](https://github.com/BelfrySCAD/BOSL2) (BSD-2-Clause). [Manifold](https://github.com/elalish/manifold) (Apache-2.0) finds where they run into each other and how large the gaps are. All three are open-source projects, and Pagespool is not affiliated with any of them.

## Trademarks

The product names here belong to their owners. Pagespool is not affiliated with or endorsed by any of them.
