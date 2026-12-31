# Robot & RC Car Design for 3D Printing

Describe a robot arm, a gripper, a walking robot or an RC car and get its parts as STL files for your 3D printer. The parts are designed around the servos and motors you name, and every joint is moved before you print, to find where something hits.

## What you can ask

- "Design a robot arm with three joints for SG90 servos and a gripper, and show me how far each joint can turn."
- "Make the chassis of a 1:16 RC truck with a steering front axle for a servo and a TT motor at the back."
- "Design a small four-legged robot with eight SG90 servos and check that the legs don't hit each other when it walks."

## What you get

- An STL file for every part you print, each turned the way it prints, in one zip
- A picture of six positions, with every place where parts run into each other ringed in red
- A film of the movement as a GIF
- The smallest gap between moving parts in millimeters, and the angles that are free
- The OpenSCAD code, which you can open and change on your computer
- A list of what to buy and the order of putting it together

To change something, say so in the chat: a longer arm, another servo, a wider track. Claude sends only the change, and the whole robot is tested again. The design stays saved, so you can go on in another chat.

## What it can't do

The parts are rigid in the test. Bending, springs, weight and friction are not calculated, so nothing here says whether a servo is strong enough or a leg breaks. Claude works out the load on a shoulder roughly and tells you the number. The test looks at up to 61 positions and at nothing between them.

It doesn't design drones that have to fly. It doesn't copy the body of a car maker's model or a robot from a film or a game; it offers a design of its own instead.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A test of the whole design is one run, however many parts it has, and so is each changed version. The same design tested again uses none, but one run has to be left for the call. A design that OpenSCAD can't make uses none either. One test takes up to 24 parts in up to 61 positions, and up to 4 minutes. An account has room for 50 saved designs. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the OpenSCAD code of your design, the names of its parts and their movements to api.pagespool.com. Pagespool saves them in your account, so that you can go on later: for 7 days after the last test, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete the design and it is deleted at once. The picture, the film and the STL files are deleted after 24 hours. A download link works for 60 minutes, and anyone who has it can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your design.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The parts are made by [OpenSCAD](https://openscad.org/) (GPL-2.0-or-later) with the library [BOSL2](https://github.com/BelfrySCAD/BOSL2) (BSD-2-Clause). [Manifold](https://github.com/elalish/manifold) (Apache-2.0) finds where they run into each other and how large the gaps are. All three are open-source projects, and Pagespool is not affiliated with any of them.

## Trademarks

Product names of servos and motors are used only to say which part a design fits, and belong to their owners. Pagespool is not affiliated with or endorsed by any of them.
