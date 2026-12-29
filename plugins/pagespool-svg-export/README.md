# SVG Logo & Icon Maker

Describe a logo, an icon, a badge, a label or a sign and get it as a file you can use. Claude draws it as SVG and makes a PNG of it for the screen. For print, Inkscape exports it as a PDF or EPS. The plugin also converts an SVG you already have to the size and background you need.

## What you can ask

- "Draw a simple logo for an invented bakery and give it to me as a PNG 2000 pixels wide with a transparent background."
- "Make a round badge with the words Open day as a PDF for print."
- "Convert this SVG to a PNG 1024 pixels wide on a white background: https://www.w3.org/Icons/SVG/svg-logo-v.svg"

## What you get

- For a drawing Claude makes: the SVG, so you can change it later, and a PNG, transparent or on the color you name. Claude makes both in its own workspace, without an account.
- For print: a PDF or EPS from the connector, which keeps shapes and text as vector graphics
- For an SVG file behind a public link: a PNG of up to 8000 pixels a side, a PDF or an EPS from the connector
- A note on the font, if yours had to be replaced

Colors in the PDF and EPS are RGB. If a print shop asks for CMYK, the file has to be converted first. The connector doesn't trace photos into shapes, and it doesn't control the Inkscape program on your computer.

## Account and limits

A logo as SVG and PNG needs no account, because Claude makes both files itself. Print files and SVG files behind a link go through the connector and need a free Pagespool account. So does a PNG in a chat where Claude can't create files. Claude asks you to sign in the first time.

The free account starts with a few free runs on this connector and then has two a day. Each file it exports takes one run, so a PDF and an EPS of the same drawing take two. A failed export uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

For the connector, SVG code can be up to 256 KB and a linked SVG file up to 25 MB. A PNG from it can have up to 40 megapixels. A run gets 40 seconds. Compressed SVG (.svgz) isn't read.

The connector doesn't load your own fonts or web fonts. It sets text in a font the server has, such as Open Sans, Roboto, Lato, Noto or Liberation, which has the letter widths of Arial.

## Data

What Claude makes in its own workspace isn't sent to Pagespool. When Claude uses the connector, the plugin sends the SVG code of your drawing, or the link to your SVG file, to api.pagespool.com, which downloads a linked file itself. Inkscape gets the drawing in memory and leaves no file of it. If Claude passes on an SVG file you attached, it is saved on the server until the call ends and deleted then. The PNG, PDF or EPS waits in memory for 60 minutes behind a download link and is deleted then. Anyone who has the link can download the file during that time.

Usage records say which tool was called, when and how the call ended. They don't contain your drawing. Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The connector exports files with [Inkscape](https://inkscape.org/). Inkscape™ is a trademark of the Software Freedom Conservancy, which holds it for the Inkscape Project. Pagespool is not affiliated with or endorsed by the Inkscape Project or the Software Freedom Conservancy.
