# Pagespool for Inkscape

Describe a logo, an icon, a badge, a label or a sign and get it as a file you can use. Claude draws it as SVG and has Inkscape export it as a PNG for the screen, or as a PDF or EPS for print. It also converts an SVG you already have to the size and background you need.

## What you can ask

- "Draw a simple logo for an invented bakery and give it to me as a PNG 2000 pixels wide with a transparent background."
- "Make a round badge with the words Open day as a PDF for print."
- "Convert this SVG to a PNG 1024 pixels wide on a white background: https://www.w3.org/Icons/SVG/svg-logo-v.svg"

## What you get

- A PNG of up to 8000 pixels a side, transparent or on the color you name, or a PDF or EPS that keeps shapes and text as vector graphics
- For a drawing Claude made, the SVG code, so you can change it later
- A note on the font, if yours had to be replaced

Colors in the PDF and EPS are RGB. If a print shop asks for CMYK, the file has to be converted first. The connector doesn't trace photos into shapes, and it doesn't control the Inkscape program on your computer.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account has two runs a day on this connector. Each exported file takes one run, so a PNG and a PDF of the same drawing take both. A failed export uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

SVG code can be up to 256 KB and a linked SVG file up to 25 MB. A PNG can have up to 40 megapixels. A run gets 40 seconds. Compressed SVG (.svgz) isn't read.

Your own fonts and web fonts aren't loaded. Text is set in a font the server has, such as Open Sans, Roboto, Lato, Noto or Liberation, which has the letter widths of Arial.

## Data

The plugin sends the SVG code of your drawing, or the link to your SVG file, to api.pagespool.com, which downloads a linked file itself. Inkscape gets the drawing in memory and leaves no file of it. If Claude passes on an SVG file you attached, it is saved on the server until the call ends and deleted then. The PNG, PDF or EPS waits in memory for 60 minutes behind a download link and is deleted then. Anyone who has the link can download the file during that time.

Usage records say which tool was called, when and how the call ended. They don't contain your drawing. Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Files are exported with [Inkscape](https://inkscape.org/). Inkscape™ is a trademark of the Software Freedom Conservancy, which holds it for the Inkscape Project. Pagespool is not affiliated with or endorsed by the Inkscape Project or the Software Freedom Conservancy.
