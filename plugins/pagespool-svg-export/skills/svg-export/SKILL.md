---
name: svg-export
description: Use before drawing or converting an SVG that has to become a PNG, PDF or EPS file, for example a logo, icon, badge, sticker, label, sign or diagram, or when an exported SVG came out black, without its text or in the wrong font. Knows which SVG colors, fonts and elements Inkscape drops or turns black without a warning, which size and format suit screen or print, and how to spend the two free runs a day. Not for photos, for tracing a picture into shapes or for operating the Inkscape program on a computer.
---

# SVG export

Draw or take an SVG, export it with Inkscape, and hand over a file that looks as it was meant to.

## Ask, then assume

Ask, in one message, only for what the drawing can't do without: the exact words on it, and where it will be used. Assume the rest and say what you assumed. Draw original marks, not a copy of an existing brand.

## Write SVG that survives the export

These go wrong without any warning in the answer:

| In the SVG | Result | Write instead |
|---|---|---|
| `rgba(...)`, `oklch(...)`, 8-digit hex such as `#00aa5580` | black | 6-digit hex with `fill-opacity` or `stroke-opacity` |
| `var(--x)`; a `:root{--x:...}` block also breaks the rule after it | black | the hex value itself |
| `currentColor` without a `color` on a parent | black | set `color` on a parent, or use hex |
| HTML text in `foreignObject`, as Mermaid and other diagram tools export it | missing | `<text>` |
| `@import` or a link to a web font | another font | a font from the list below |
| Emoji | black and white, or missing | shapes |

Class rules in a `<style>` block and text on a path work. A linked picture shows as a red cross and counts in `missing_images`: embed it as a data: URI.

Fonts on the server: Liberation Sans, Serif and Mono (same widths as Arial, Times New Roman and Courier New), Carlito (as Calibri), Caladea (as Cambria), DejaVu, Noto, Noto CJK, Open Sans, Roboto, Lato. Any other font, such as Poppins, Montserrat, Georgia or Inter, is replaced and the answer doesn't say so. Name one from the list in the code. If the person asked for a font that isn't there, don't stop to ask: finish the file in the closest one, and say at hand-over which one you used and that their own font needs the SVG code and a computer that has it. Never spend a run on testing a font, and don't fetch a font's outlines from the web.

Also:

- Put `xmlns="http://www.w3.org/2000/svg"` and a `viewBox` on the root.
- Leave a margin around text: a replacement font can be wider.
- For print, give the root its size in mm with a matching viewBox, such as `width="80mm" height="80mm" viewBox="0 0 80 80"`. Without a unit, 1 unit is 1/96 inch, and the PDF page has the drawing's own size. If the piece is cut to size, add 3 mm of bleed on each side: the page is 6 mm wider and higher, the background runs to its edge, and the text stays well inside the cut.
- Keep a logo to a few shapes and colors, still legible at 32 pixels.

Check an SVG you were given for the same faults. If its text is in the chat, correct it and send it as code.

## Choose the export

- SVG code you wrote, or an attached SVG whose text you can read, up to 256 KB: `convert_svg_code_to_png`, `convert_svg_code_to_pdf`, `convert_svg_code_to_eps`.
- A public link to an .svg file: `convert_svg_link_to_png`, `convert_svg_link_to_pdf`, `convert_svg_link_to_eps`. On GitHub, use the raw link.
- A larger attached file: `convert_local_svg_to_png` and its PDF and EPS twins, if they take the file. Otherwise ask for a public link, and say that anyone with that link can open the file.

A .svgz isn't read; ask for the plain .svg.

A free account has two runs a day on this connector, and each export is one. Keep the last run for the file the person asked for:

- For the screen: one PNG at the largest size needed, since it scales down well. The second run stays free for a correction.
- For print: a PNG first, since only its answer contains the picture; you can't see a PDF or an EPS. Correct what is off in the code, then export the PDF with the second run. If only one run is left today, export the PDF directly.
- EPS only when a print shop or a layout program asks for it.

Options: `width` and `height` from 1 to 8000 pixels, up to 40 megapixels; one of them keeps the proportions. `background` is a color as `#rrggbb`; without it the background stays transparent. For a print shop or a logo, set `text_as_paths` to true, so that the PDF or EPS needs no font. Its text can then no longer be selected.

## Check before you hand it over

- Nothing is black that should have a color.
- No text is cut off or missing, and the words are spelled as asked.
- `missing_images` is 0.

If something is off, correct the code before the next export. If no run is left, name the fault and give the corrected code instead of calling the file finished.

## Hand it over

1. The download link, which works for 60 minutes. Tell the person to save the file now. Anyone with the link can download it.
2. The size, the font and your assumptions. For print, say that the colors are RGB, not CMYK, and give the finished size and the 3 mm bleed, so that the person can tell the print shop.
3. For a drawing you made or corrected, the complete SVG code in a code block, so that it outlives the link.

## When it doesn't work

- `unreadable_drawing`: the XML is damaged. Repair it and send it again; a failed call uses no run.
- `picture_too_large`: ask for a smaller `width` or `height`.
- `too_complex` or `engine_timeout`: use fewer objects and filter effects.
- `engine_busy`: send the same drawing again in a moment.
- Today's runs are used up: pass that on in one sentence, don't call again, and give the SVG code, which opens in a browser and in Inkscape.
- The tools are missing: the person has to connect the connector on this plugin's page first.
