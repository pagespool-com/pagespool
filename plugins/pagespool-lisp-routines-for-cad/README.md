# LISP Routines for CAD

Say which job in your drawings takes too long by hand, and Claude writes a LISP routine for it. Or paste a routine that stops with an error. The code runs on a test drawing before you get it, so a missing parenthesis or a wrong argument shows there and not in your program.

## What you can ask

- "Write a LISP that adds up the length of all lines and polylines per layer and puts a table with the result in the drawing."
- "This routine says bad argument type when I select nothing. Mend it." (paste the code)
- "Make a command that numbers the blocks I pick, starting at a number I type."

## What you get

- The routine as a .lsp file, and the code in the chat
- Pictures of the test drawing before and after, with new and changed objects in color
- The test drawing as DXF and the pictures as PDF
- How to load it with APPLOAD, what it asks, and what was tested

Say what should be different, also in a new chat, and Claude changes only that part and tests again.

## What it can't do

The tests don't run in AutoCAD. They run in an interpreter for AutoLISP that belongs to Pagespool. It knows the language, the usual commands, entities, layers, blocks, selection sets and the usual Visual LISP functions. Dialogs (DCL), layouts, plotting, 3D and files from outside are missing. If your routine needs something that is missing, Claude says so and tests the part around it.

Claude doesn't see your drawing and can't open a DWG. It builds a small drawing from what you say about yours, so name your layers and blocks. Try the finished routine on a copy of a drawing first.

The .lsp file is plain AutoLISP text. Other CAD programs load AutoLISP too, and each lacks some functions. Nobody has loaded the routines of this plugin into every one of them.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A call in which every test runs to its end takes one run. A test that stops with an error uses none, and neither does a call that is refused. A call takes a routine of up to 200,000 characters and up to eight tests, and has 40 seconds. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the code of the routine, the test drawing and the tests to api.pagespool.com. Pagespool runs it in a simulation, whose copy is deleted when the call ends. It saves the routine with its title in your account, with up to 10 versions, so that you can go on later: for 7 days after its last run, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a routine and it is deleted at once. The finished files wait in memory for 60 minutes behind their download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the routine was. They don't contain the code or the pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The routines run in Pagespool's own interpreter. The DXF file is written with [ezdxf](https://ezdxf.mozman.at/) (MIT).

## Trademarks

Autodesk, AutoCAD and AutoLISP are trademarks of Autodesk, Inc. The other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by Autodesk or any of them.
