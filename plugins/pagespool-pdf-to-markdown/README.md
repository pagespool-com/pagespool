# PDF to Markdown

Convert PDFs to Markdown in a Claude chat, from a public link or an attached file. A long PDF comes back as one file with its outline, and up to 10 linked PDFs convert in one go. Word files, web pages and scanned PDFs work too.

## What you can ask

- "Convert https://www.rfc-editor.org/rfc/rfc8959.pdf to Markdown and set the headings."
- "Turn https://www.rfc-editor.org/rfc/rfc9110.pdf into one Markdown file I can download, and show me its outline."
- "Put these into one Markdown file: https://www.rfc-editor.org/rfc/rfc9111.pdf and https://www.rfc-editor.org/rfc/rfc9112.pdf"

## What you get

- The Markdown in the chat, or a download link for a long document or a batch
- The wording of the document, unchanged (OCR can misread a character in a scan)
- Headings, if you want them: the text of a PDF comes without any, and Claude can set them from the section titles

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account has two runs a day on this connector, and one conversion is one run. A batch of linked PDFs is one conversion.

| What you convert | Limit |
|---|---|
| A file or a linked PDF, as text in the chat | 8 MB |
| A long linked PDF, as a file | 200 pages a run, up to 20 MB |
| 2 to 10 linked PDFs | 200 pages in total, 8 MB each |
| An attached PDF with OCR, or with its tables and headings kept | 3 pages a run |

Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the link or the attached file to api.pagespool.com. A linked file is downloaded once and converted in memory. An attached file waits in memory for its conversion, for at most 60 minutes. Neither the file nor the Markdown is saved, except a Markdown file behind a download link, which waits in memory for 60 minutes and is deleted then. Anyone who has the link can download it during that time. Usage records say which tool was called, when and how the call ended, with the file type and ranges of its size and page count. They don't contain the file, its name or the link.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Conversion runs on MarkItDown, an open-source project from Microsoft. Tables, headings and scans of attached PDFs are read with Docling. Docling™ is a trademark of LF Projects, LLC. Pagespool is not affiliated with Microsoft or LF Projects.
