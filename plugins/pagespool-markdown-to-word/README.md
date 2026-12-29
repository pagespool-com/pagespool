# Markdown to Word

Give Claude a text in Markdown and get a Word document that you can go on editing.

## What you can ask

- "Turn the attached notes.md into a Word document on Letter paper."
- "Give me your last answer as a Word file, with a table of contents."
- "Write a one-page guide for our cat sitter and give it to me as a Word document that I can edit."
- "Make a Word document and an EPUB of my short story."

## What you get

- A .docx file with Word's own heading styles, lists, tables, footnotes, code, links, tick boxes and equations
- A clean, a warm or a black and white look, on A4 or Letter paper
- A table of contents, if you want one or if the text is long
- Page numbers, chapters on new pages and large print, as you ask for them
- On request, an EPUB book of the same text for an e-reader
- A check of the finished file, which counts the words and lines of code that arrived unchanged

## What it can't do

Pictures aren't loaded. Each one's description stands in brackets in its place, and Claude tells you which ones are missing. It makes no PDF and no tracked changes, fills in no company template and changes no Word file that already exists. Diagrams written as code, such as Mermaid, stay in the document as code.

Word can break the pages elsewhere than the picture in the chat shows. A table of contents gets its page numbers when you update it in Word: right-click the line below it and choose Update Field.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A document takes one run, with or without the EPUB. A text can have up to 200,000 characters, about 60 printed pages. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the text, the title and the author's name if you gave one to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the text or the title.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Documents are converted with [Pandoc](https://pandoc.org/), a free program. Word is a trademark of Microsoft. Pagespool is not affiliated with Microsoft or the Pandoc project.
