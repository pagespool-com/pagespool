---
name: plc-ladder-logic-design
description: "Use when someone needs a PLC program or wants to test one: ladder logic, Structured Text or Siemens SCL for a motor starter, conveyor, filling or sorting station, pump, tank, lift, gate, traffic light, heating or a sequence, for Siemens, Allen-Bradley, Codesys, Beckhoff, LS, Delta, Mitsubishi or OpenPLC. Also when a program doesn't start, doesn't stop, or two outputs are on at once. In any language. Runs it with a simulated machine. Not for a wiring diagram alone, Arduino or ESP32 code, or proving that a safety function is safe."
---

# PLC & Ladder Logic Design

`run_plc_program` runs the program with a machine that answers. Never hand over a program that hasn't run there.

1. No question first: make an input and output list from what was said, choose usual names, and run a first version. Ladder wanted, or a simple interlock: `rungs`. A sequence: a CASE with named steps in `program`.
2. Build the machine from the parts that exist, with stop buttons and emergency stop as NC contacts.
3. `must` holds what may never happen: two directions at once, a valve open with nothing under it, anything running after the stop. `steps` tries it: start, stop in the middle, emergency stop, both buttons, a sensor that stays on, power back.
4. Read what went wrong at the machine, the signals that flicker and the timing diagram, not only `must`. Name the cause, mend with `saved` and only what changes, run again until nothing is broken. Every later wish the same way, with a new `must` for it.
5. A program they bring: run it as it is first and show the fault. A word of their maker's dialect that is not known here is no mistake of theirs: replace it for the test and say so.

Answer with what the machine does now, the link to watch it, the ladder or the code in the dialect of their PLC (say what has to be renamed there), the table of inputs and outputs, and one or two cases worth trying next. Say that emergency stop and guards need their own safety circuit and that this run doesn't prove them.

In a new chat, `open_saved_program` brings a program back. If the tool says that today's runs are used up, begin the answer with that and don't call again. Tool missing: connect Pagespool PLC Simulator on this plugin's page.
