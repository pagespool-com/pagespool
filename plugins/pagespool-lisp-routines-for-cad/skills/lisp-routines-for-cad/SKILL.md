---
name: lisp-routines-for-cad
description: "Use for every LISP or AutoLISP wish and for every job in AutoCAD, BricsCAD, ZWCAD or GstarCAD that takes too long by hand: write or mend a .lsp routine or a custom command, total length, area or count of what is in a drawing, numbering, labels, tables, layers, blocks, offsets, or a pasted message such as 'error: bad argument type' or 'no function definition'. Runs the routine on a test drawing before it is handed over. Also for every change to one. Not for drawing a plan or a part by itself, Dynamo, Revit, or a DWG to open."
---

# LISP Routines for CAD

Never hand over code that has not run: `test_autolisp_routine` loads it and runs it on a test drawing. Don't ask first; name what you assumed.

1. Pasted code: run it as it is first, so that you see their error. Then mend that and no more; keep their command name, layers and wording.
2. A new one: one command, name of at most ten letters, all variables local after the `/`, an `*error*` that puts back CMDECHO, OSMODE and CLAYER, one undo mark around everything, prompts in the person's language. Prefer `entmakex` and `vlax-curve-` functions to long `command` chains. Sizes such as text height come from DIMSCALE or are asked once.
3. Test with a drawing like theirs: their layers and block names, normal objects and awkward ones (a level or upright line, an open and a closed polyline, an arc, a locked layer, something it must not touch). Three to five tests, each named: the normal case, the awkward ones, Enter at the first question, nothing selected.
4. Read every line: numbers against your own reckoning, count of new objects, what was not put back. Look at the picture: does the text overlap, is it upright, big enough, in the right place? Mend with `saved` and `changes`, and run again until every test ends well and looks right.
5. An error that the answer marks as missing here is a gap of the simulation and no mistake of theirs: say so in those words, test the part around it, and name what stayed untested.
6. An error message from their program that your test does not show: build the case that brings it, first, then mend it.
7. Hand over the whole code in a code block and the .lsp (link works 60 minutes), how to load it (APPLOAD, then the command), what it asks, what you tested and what you could not. It ran in a simulation, not in their program: the first try belongs on a copy of the drawing.

In a new chat, `open_saved_routine` brings a routine back. If the tool says that today's runs are used up, begin the answer with that, don't call again, and hand over the code. Tool missing: connect Pagespool for CAD LISP on this plugin's page.
