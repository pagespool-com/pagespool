---
name: svg-export
description: Use when someone wants a logo, icon, badge, sticker or label designed, for a business, app, club, family or event, or wants an SVG turned into a PNG, PDF or EPS file. Not for photos or for tracing a picture.
---

# SVG export

## Make it first, then ask

Hand over a finished version in your first answer, even when the request is one line. Use a placeholder name where none was given, and choose style and colors yourself. Say what you assumed, and only then ask what to change. Draw original marks, not a copy of an existing brand.

## Where each file is made

- SVG and PNG: in your own workspace, with a renderer there such as `rsvg-convert` or CairoSVG. This needs no account and no connector.
- PDF and EPS for print, with the text as paths, and any export of an SVG behind a public link: this plugin's connector, which runs Inkscape.
- PNG when you have no workspace to make files in: the connector.

If the connector is missing or not signed in, still deliver the SVG and the PNG, and say in one sentence that print files need the connector on this plugin's page.

## Write SVG that survives the export

Inkscape gets these wrong without a warning. Avoid them from the start:

| In the SVG | Result | Write instead |
|---|---|---|
| `rgba(...)`, `oklch(...)`, 8-digit hex such as `#00aa5580` | black | 6-digit hex with `fill-opacity` or `stroke-opacity` |
| `var(--x)`; a `:root{--x:...}` block also breaks the rule after it | black | the hex value itself |
| `currentColor` without a `color` on a parent | black | set `color` on a parent, or use hex |
| HTML text in `foreignObject`, as Mermaid and other diagram tools export it | missing | `<text>` |
| `@import` or a link to a web font | another font | a font from the list below |
| Emoji | black and white, or missing | shapes |

Class rules in a `<style>` block and text on a path work. A linked picture shows as a red cross and counts in `missing_images`: embed it as a data: URI.

The connector has these fonts: Liberation Sans, Serif and Mono (same widths as Arial, Times New Roman and Courier New), Carlito (as Calibri), Caladea (as Cambria), DejaVu, Noto, Noto CJK, Open Sans, Roboto, Lato. It replaces any other font, such as Poppins, Montserrat or Inter, and doesn't say so. If the person asked for a font you don't have, use the closest one, and say at hand-over which one it is and that their own font needs the SVG and a computer that has it. Never spend a run on testing a font, and don't fetch a font's outlines from the web.

Also:

- Put `xmlns="http://www.w3.org/2000/svg"` and a `viewBox` on the root.
- Leave a margin around text: a replacement font can be wider.
- For print, give the root its size in mm with a matching viewBox, such as `width="80mm" height="80mm" viewBox="0 0 80 80"`. Without a unit, 1 unit is 1/96 inch, and the PDF page has the drawing's own size. If the piece is cut to size, add 3 mm of bleed on each side: the page is 6 mm wider and higher, the background runs to its edge, and the text stays well inside the cut.
- Keep a logo to a few shapes and colors, still legible at 32 pixels.

Correct the same faults in an SVG you were given.

## Export with the connector

- SVG code you wrote, or an attached SVG whose text you can read, up to 256 KB: `convert_svg_code_to_pdf` and its EPS and PNG twins.
- A public link to an .svg file: `convert_svg_link_to_pdf` and its twins. On GitHub, use the raw link.
- A larger attached file: `convert_local_svg_to_pdf` and its twins, if they take the file. Otherwise ask for a public link, and say that anyone with it can open the file.
- A .svgz isn't read; ask for the plain .svg.

A free account starts with a few free runs on this connector and then has two a day. Each export is one run; say so before a longer series. You can't see a PDF or an EPS, so check the drawing as a PNG in your workspace and export only the final version. Without a workspace, export a PNG first. A second or third one to fix what it shows is fine. Then export the print file. Make an EPS only when a print shop or a layout program asks for it.

Options: `width` and `height` from 1 to 8000 pixels, up to 40 megapixels; one of them keeps the proportions. `background` is a color as `#rrggbb`; without it the background stays transparent. For a logo or a print shop, set `text_as_paths` to true: the PDF or EPS then needs no font, and its text can't be selected.

## Check before you hand it over

Look at the PNG:

- Nothing is black that should have a color.
- No text is cut off or missing, and the words are spelled as asked.
- After an export, `missing_images` is 0.

Correct what is off before you export or hand over. If a print file is wrong and no run is left, name the fault.

## Hand it over

1. The SVG and the PNG as files. If you can't send files, or the person asked for code, the complete SVG code in a code block.
2. For an export, the download link, which works for 60 minutes. Tell the person to save the file now, and that anyone with the link can download it.
3. The size, the font and your assumptions. For print, say that the colors are RGB, not CMYK, and give the finished size and the 3 mm bleed, so that the person can tell the print shop.

## When an export doesn't work

- `unreadable_drawing`: the XML is damaged. Repair it and send it again; a failed call uses no run.
- `picture_too_large`: ask for a smaller `width` or `height`.
- `too_complex` or `engine_timeout`: use fewer objects and filter effects.
- `engine_busy`: send the same drawing again in a moment.
- Today's runs are used up: pass that on in one sentence, don't call again, and hand over the SVG and the PNG.
