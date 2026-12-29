# PCB Checker for KiCad

Have a KiCad PCB or schematic checked before you order the circuit board. Claude runs KiCad's own design rule check or electrical rule check, sorts the findings and tells you what each one means, where it is and how to fix it in KiCad. It can also export the files a manufacturer needs. It reads your design and changes nothing in it.

## What you can ask

- "Check this KiCad project before I order the board: https://gitlab.com/kicad/code/kicad/-/archive/10.0.9/kicad-10.0.9.zip?path=demos/pic_programmer"
- "Check the schematic in this project for electrical errors: https://gitlab.com/kicad/code/kicad/-/archive/10.0.9/kicad-10.0.9.zip?path=demos/pic_programmer"
- "Export the Gerber and drill files of this project: https://gitlab.com/kicad/code/kicad/-/archive/10.0.9/kicad-10.0.9.zip?path=demos/pic_programmer"

The link is a demo project from KiCad. Put a public link to your own zipped project in its place.

Send the whole project folder as a zip, not a single file. Sent alone, the board file of this demo project gave 17 findings and the schematic file 117. They came from missing project files and from KiCad's default rules. The zipped project gave none, because it brings its own rules, libraries and sub-sheets.

## What you get

- A verdict in one sentence, then the findings: what to fix before you order, and what is cosmetic
- A link to KiCad's full report
- If you ask for them, Gerber and drill files in one zip, the schematic as a PDF, a picture of the board, or a parts list as CSV

A clean check means that the design follows its own rules. It doesn't show that the circuit works. There is no pick-and-place file, and the parts list has no manufacturer part numbers.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each check, export or picture takes one run, and a failed call uses none. A file or zipped project can be up to 25 MB, with one board in it. KiCad 10 runs the checks: it opens files from older versions, but not from a newer one. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the link to your design to api.pagespool.com, which downloads the file and deletes it when the call ends. If Claude passes on a file you attached, it is saved on the server until the call ends and deleted then. The report and the exported files wait in memory for 60 minutes behind a download link and are deleted then. Anyone who has the link can download them during that time. Claude may open the report with its own web fetch.

Anyone who has a public link to your project can read the design, so don't publish a private one only for a check.

Usage records say which tool was called, when and how the call ended. They don't contain your design. Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Checks and exports run on the command-line tool of [KiCad](https://www.kicad.org/). KiCad® is a registered trademark of LF Projects, LLC. Pagespool is not affiliated with the KiCad project.
