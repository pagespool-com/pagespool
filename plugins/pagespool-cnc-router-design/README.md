# CNC Router Design

Describe what you want to cut, and Claude designs it, writes the G-code for your CNC router and cuts it in a simulation. You see the finished piece, the time it takes and which bit does what before you use any wood.

## What you can ask

- "Make a pine sign 24 x 8 inches that says WELCOME, V-carved, with a border. I have a Shapeoko."
- "Design a walnut tray, 300 x 200 mm, with three compartments and rounded corners."
- "Take the outline 2 mm deeper and make the letters bigger."

## What you get

- The G-code as a file for GRBL, Mach3, Mach4, LinuxCNC or a Fanuc or Haas control
- A picture of the finished piece and of the tool's path
- A setup sheet as PDF with the tools, speeds, feeds, depths and the zero
- The time, and everything that would go wrong, such as a piece that comes loose

Say what should be different, also in a new chat, and Claude changes only that part and cuts it again.

## What it can't do

It is a simulation, and no machine has cut one of these programs yet. First run the program in the air, with the bit lifted well above the material and a hand on the stop. Speeds and feeds are a start: your machine and your material decide. Clamps and the tool holder are not simulated.

It makes flat work with three axes: letters, pockets, holes, slots and outlines. 3D reliefs from an STL file, a lathe and a fourth axis are not part of it. A logo works as an SVG path, a photo doesn't.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each time a program is cut in the simulation takes one run, and so does a changed one. A call that is refused uses none. A call takes up to 60 operations with 12 tools, material of up to 3000 x 3000 x 300 mm, and has 40 seconds. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the material, the tools, the shapes and the G-code to api.pagespool.com. Pagespool runs it in a simulation, whose copy is deleted when the call ends. It saves the program with its title in your account, with up to 10 versions, so that you can go on later: for 7 days after its last run, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a program and it is deleted at once. The finished files wait in memory for 60 minutes behind their download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the program was. They don't contain the program or the pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The toolpaths and the simulation are Pagespool's own code. Its reading of G-code was compared with the interpreter of [LinuxCNC](https://linuxcnc.org/) on December 30, 2026: the paths were the same, and the volumes cut were within 0.3 %.

## Trademarks

The names of machines and controls here are trademarks of their owners. Pagespool is an independent service and not affiliated with any of them.
