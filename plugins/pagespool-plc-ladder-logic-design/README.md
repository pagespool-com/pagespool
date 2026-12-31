# PLC & Ladder Logic Design

Describe what a machine should do, and Claude writes the PLC program for it in ladder logic or Structured Text. The program runs with a simulated machine first: somebody presses start, a bottle arrives, the stop button is hit in the middle. You see what happens and when.

## What you can ask

- "Ladder logic for an elevator with 3 floors."
- "Write the PLC program for a conveyor that stops for one second at the filler and pushes bottles without a cap off the belt."
- "Two of my outputs are on at the same time. Find out why." (paste the program)

## What you get

- Pictures of the machine and a timing diagram of the signals
- The ladder diagram, or the code as Structured Text in a .st file
- A page that plays the run in your browser, and a PDF
- When one of your rules was broken, and what went wrong at the machine

Say what should be different, also in a new chat, and Claude changes only that part and runs it again.

## What it can't do

It tests logic and no safety function. An emergency stop, a guard or a two-hand control is never a matter of the program alone. It needs its own safety circuit and somebody who is qualified to check it on the real machine.

The program is in a dialect of its own, close to IEC 61131-3. You type or paste it into the software of your PLC's maker and adapt names, addresses and timers there. The plugin writes no project files and connects to no PLC. Function block diagrams and sequential function charts are missing.

The simulated machine is simple. Belts, cylinders and tanks move at even speeds, without weight or friction. No program from here has run on a real PLC yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A program that runs takes one run, also when it breaks a rule. A program that can't be read or stops on its way uses none. A call takes up to 60,000 characters or 60 rungs, a machine with up to 24 parts and up to 600 seconds of machine time, and has 40 seconds. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the program, the machine, the steps and the rules to api.pagespool.com. Pagespool runs it in a simulation, whose copy is deleted when the call ends. It saves the program with its title in your account, with up to 10 versions, so that you can go on later: for 7 days after its last run, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a program and it is deleted at once. The finished files wait in memory for 60 minutes behind their download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the program was. They don't contain the program or the pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The programs run in Pagespool's own simulator.

## Trademarks

The product names here are trademarks of their owners. Pagespool is an independent service and not affiliated with any maker of PLCs.
