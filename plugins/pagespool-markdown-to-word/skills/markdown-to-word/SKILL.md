---
name: markdown-to-word
description: Use when someone wants text as a Word document (.docx) that they can edit, or as an EPUB book for an e-reader such as a Kobo or Kindle. Covers Markdown they already have, such as notes, a README, an Obsidian page or an exported chat, and text that Claude writes for them, such as a guide, a letter, a report, a handbook or a story. Converts the whole text with Pandoc and keeps headings, lists, tables, footnotes, code and formulas as real Word elements, with page numbers, a table of contents, chapters on new pages or large print if wanted, in any language, also Arabic and Hebrew. Makes no tracked changes and leaves pictures out. Not for changing or reading a Word file that already exists, for filling in a company template, or for making a PDF.
---

# Markdown to Word

Turn Markdown into a Word document with `convert_markdown_to_word`, and into an EPUB book if the person wants one.

## The text

- Send the whole text, word for word. Never shorten it, and never put a summary or a remark such as "rest unchanged" in its place.
- For a file the person attached, read it completely first. For an answer of yours, take that answer and leave out the sentences around it.
- If you write the text yourself, write it in Markdown and send that.
- If the text only looks like Markdown, such as bullets typed as •, make real lists and headings of them. Change no words.
- Text without any marks also works. Add headings only if the person wants the text structured.

## The fields

- `title` for the title above the text. Don't repeat it as the first heading in `markdown`. Leave it out for a letter.
- `author`, `date` and `subtitle` only when the person or the text gives them.
- `line_breaks` is true for a poem, an address, a recipe or notes written line by line.
- `contents`: leave it out, unless the person wants or doesn't want a table of contents.
- `look`: clean for work and school, warm for letters, recipes and stories, print for black and white.
- `text_size` in points only when the person wants larger or smaller letters. For someone who sees poorly, 18 or more, up to 24.
- `chapters_on_new_pages` is true for a handbook or a book.
- `page_numbers` are printed from the second page on. Set it to false for a letter, or when the person wants none.
- `paper` is letter for the United States and Canada.
- `epub` only when a book or an e-reader is mentioned.
- `language` always. For a text that isn't in English, fill in all `labels` as well.

## Check and hand over

`checked_against_the_markdown` in `facts` says how many words and lines of code were found again, unchanged, when the finished file was read back. If all are there, tell the person that the text arrived unchanged, and don't ask them to test it. If words are missing, or if the counts of headings, tables, footnotes and formulas don't fit the text, look for the broken place in the Markdown, repair it and call once more. Look at the first pages in the picture too.

Give the link to the .docx file, which works for 60 minutes. Then say what the person has to know, if it applies:

- Pictures aren't loaded. The description of each stands in brackets in its place. Name them, so that they can be put in by hand.
- Table rows with a cell too few or too many and footnotes without a text, which `left_out` names. They are faults of the text, so ask instead of filling them in.
- A file called document with the date, when the title has no Latin letters. The person can rename it.
- The table of contents has no page numbers yet. A line below it says how Word adds them: right-click there and choose Update Field. The line goes away then.
- Signs that weren't read and stand in the document as they were typed, which `left_out` names.
- Where pages can break elsewhere in Word, if `picture_differs_from_word` is there. `pages` is counted from the picture.

Point to the link, since the person may not see the picture you got.

## What it can't do

- A PDF. In Word it is one step: save the document as PDF.
- Tracked changes and comments. A text with marks for them, such as `[word]{.insertion}`, is refused.
- A company template, or changes to a Word file that exists already.
- Diagrams written as code, such as Mermaid. They stay in the document as code.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tool is missing: the person has to connect the connector on this plugin's page first.
