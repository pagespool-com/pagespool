---
name: barcode-generator
description: Use when someone needs a barcode, a QR code or a sheet of barcode labels to print, such as price labels for a shop or a market stall, inventory or asset stickers, numbered labels, library or shelf labels, a UPC or EAN for a product, or the ISBN barcode for a book cover. Also for large cards and signs with a code, such as a Wi-Fi card for the tables of a cafe or a guest room, a sign with a QR code for a menu or a website, or a shipping label for cases and pallets with GS1-128, best before date and batch. Takes a list with names, prices and numbers, fits Avery label sheets, plain paper and label printers, and reads the finished codes back to check them. Gives a PDF to print, or one code as SVG, PNG and PDF. Not for reading a barcode in a photo, and not for Codabar, UPC-E, GS1 DataMatrix or a QR code with a logo in it.
---

# Barcode generator

Make a sheet of labels, a sign or cards with `make_barcode_labels`, or one code for a cover, a package or a document with `make_barcode`.

## The numbers

- Copy every number as it was given, as text and with its leading zeros.
- Never invent an EAN, UPC, ISBN or the GTIN of a case. GS1 and the ISBN agencies give those out. If the person has none and the labels stay in their own shop, school or office, make short codes of your own such as SOAP-LAV or LAP-001, and list them in your answer, because each one has to be entered once in the till or the inventory program. If they want to sell in shops or on a marketplace, they need numbers from GS1. Say that a number from a reseller may be linked to another company, and that Amazon compares numbers with GS1's database and may refuse one that doesn't match.
- If a check digit is refused, show the number and the digit that would fit, and ask the person to compare it with the original. Never change it yourself. One bad item refuses the whole call, so send the good ones again without it, and say which label is missing and why. Never drop anything else, neither an item nor some of its copies.
- Never shorten a name. If one is refused as too long for the label, take the larger sheet that the refusal names, or ask.

## The label sheet

- Ready-cut label sheets: ask which ones, unless the person said so. The Avery number or the labels per page is enough. Set `cut_lines` to false, and `skip_labels` if some places on the first sheet are empty already.
- Plain paper to cut: no question needed. Keep the cut lines, and take `letter_30` for the United States and Canada and `a4_24_margins` elsewhere.
- A label printer: `roll` with the size of one label in `label_size`.
- 24 labels on A4 come in two kinds, with a white border around the sheet (`a4_24_margins`) and without one (`a4_24`). Ask which.

## Cards and signs

For a Wi-Fi card, a sign with a QR code or a label for a shipping case, set `sheet` to `letter_cards` in the United States and Canada, and to `a4_cards` or `a5_cards` elsewhere.

- `name` is the headline, such as Free Wi-Fi. `lines` holds up to six lines of text under the code, and in "Password: abc" the part after the colon is bold. `bottom_line` is a small line at the foot.
- `cards_per_page` is 1, 2, 4 or 8, and `copies` says how many of the card. For twelve tables, twelve copies with four to a page are three sheets.
- **Wi-Fi:** the code is `WIFI:T:WPA;S:network;P:password;;`, with a backslash before each \ ; , : and " in the name or password. Write both once more into `lines`, plain and without backslashes, for guests who type them. Copy them letter by letter, and ask if one is missing.

## Shipping cases and pallets

GS1-128 carries values with their numbers in brackets, such as `(01)15060844170200(15)270930(10)L26-338A`. (01) is the number of the case, (15) best before, (17) expiry, (10) the batch, and dates are year, month, day.

- Best before and expiry are different things. If the person writes "best before" next to (17), ask which one is meant.
- Write date and batch in words into `lines` as well, so that people can read them.
- Compare `gs1_values` in `facts`, which has the values in words, with what the person wrote. `gs1_lacks` names what GS1 expects beside them, so pass it on.

## The call

- Put the whole list into one call: `copies` for several labels of the same item, `series` for numbers that count on.
- Leave `type` on auto unless the person named one. QR suits a web address, or a scan with a phone. Data Matrix suits very small labels.
- Leave a missing price empty and say which items have none. Write all prices in one form.
- `top_line` only for a name the person gave, such as the shop's.
- `number_size` is the number under the bars. Take large when it is read from a distance or in a dark storeroom. Take none only when the person asks for labels without the number, and say in one sentence that the digits help when a scan fails, because they can be typed in. If they have asked for it already, do it and don't ask again.

## Check and hand over

Look at the picture for cut or crowded names. Then read `facts`:

- `read_back` says how many codes a second program read from the finished page. Pass it on. If codes stand in `not_read` or `not_checked`, say which, and that they need a test with a scanner.
- `check_digit_was_missing_and_added` has to be in your answer, with the items it names.
- `one_code_for_several_names` too: name the products that share a code, because a scanner can't tell them apart.
- `bars_are_low` and `number_left_out`, when they are there: pass them on.
- `smallest_size`, when the person asks how small a code may be printed.

Give the link to the PDF, or for one code the SVG for a designer and the PNG for a document. The links work for 60 minutes. Tell the person to print at 100 percent and not "fit to page", and to print one page on plain paper first and hold it against the label sheet. Point to the link, since the person may not see the picture you got.

## When it doesn't work

- Codabar, UPC-E, GS1 DataMatrix and a logo in a QR code can't be made here. Code 128 is no replacement when a scanner or a trading partner expects one of them.
- One call holds 250 entries, 500 labels and 15 pages, of cards 15 different pages. Split a longer list, and say so before you start.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tools are missing: the person has to connect the connector on this plugin's page first.
