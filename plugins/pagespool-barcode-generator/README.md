# Barcode Generator

Give Claude a list and get a sheet of barcode labels to print, with names and prices if you like. Or ask for a Wi-Fi card for the table, a sign with a QR code, a label for a shipping case, or a single code for a book cover.

## What you can ask

- "Make price labels for my jams on Avery 5160 sheets, ten of each: Strawberry $8, Peach $8 and Blueberry $9.50. I have no UPC numbers, so use short codes of your own that start with JAM."
- "Make inventory stickers with barcodes for our school: 12 tablets, 4 projectors and 2 document cameras, numbered one by one, with codes such as TAB-001. I print on plain A4 paper and cut them myself."
- "Make the barcode for the back cover of my book as an SVG. The ISBN is 978-0-306-40615-7 and the price is 12.99 US dollars."
- "Make Wi-Fi cards for the twelve tables in my cafe, four on a page. The network is Bluebird Guest and the password is latte-and-cake."
- "Make a GS1-128 label for our shipping cases: GTIN 15060844170200, best before September 30, 2027, batch L26-338A."

## What you get

- A PDF with the labels, in the sizes of common Avery sheets for A4 and US Letter, for plain paper with cut lines, or for a label printer
- Large cards and signs with a headline, the code and lines of text, up to eight on a page
- Every code of the sheet as an SVG, in a zip file
- For a single code, an SVG, a PNG and a PDF in its true size
- The result of a check: a second program reads the codes from the finished page

## What it can't do

It makes no Codabar, UPC-E or GS1 DataMatrix codes and puts no logo into a QR code. The check doesn't read Data Matrix and PDF417, so try those with a scanner.

EAN, UPC and ISBN numbers come from GS1 and the ISBN agencies. Claude doesn't invent them. For things that stay in your own shop or school, it can make short codes of its own.

Print at 100 percent, and hold a first page on plain paper against your label sheet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A whole list takes one run. It can hold 250 entries and 500 labels on up to 15 pages, and a longer list takes several runs. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the codes, names, prices and texts of your labels to api.pagespool.com, for a Wi-Fi card also the network and its password. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the codes, names, prices or texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Barcodes are made with [Zint](https://www.zint.org.uk/) and read back with [ZBar](https://github.com/mchehab/zbar), both free software. Avery and QR Code are trademarks of their owners. Pagespool is not affiliated with any of them.
