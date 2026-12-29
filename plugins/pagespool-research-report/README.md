# Research Report Writer

Ask a question, or paste the links you already have, and get a short report with the source beside each figure. Claude reads the text of the most important PDFs and web pages, shows where they disagree, and ends with a list of what it read in full, in part, as a summary or not at all.

## What you can ask

- "Find the newest official reports on microplastics in drinking water and tell me what limits they suggest."
- "Is working from home good or bad for productivity? I need numbers from studies for a presentation."
- "Compare these two papers: what each one changed, the size of the models and the training data. https://arxiv.org/pdf/1706.03762 and https://arxiv.org/pdf/1810.04805"

## What you get

- The answer first, then the figures, each with its source
- The places where sources disagree, and the reason if the text gives one
- A list of the sources Claude could not read, so that you can check them or attach them yourself

## What it can't do

- Some websites refuse automated downloads. Claude names those sources and doesn't work around the refusal.
- Charts and pictures of a linked PDF are not in its text, and a table can lose its columns.
- Pages behind a login and content that a page loads with JavaScript can't be read.
- A figure that stands in a source can still be wrong. Check the ones you rely on.

A question about a PDF that you attach needs no plugin: Claude reads it by itself.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day, and reading one PDF or page with it is one run. Claude's own web search and reading don't count. A download that fails uses no run.

| What is read | Limit |
|---|---|
| A linked PDF, as text in the chat | 20 MB |
| A linked Word file or web page, as text in the chat | 8 MB |
| A long linked PDF, as a file to attach | 200 pages a run, up to 20 MB |
| 2 to 10 linked PDFs in one run, as one file to attach | 200 pages in total, 8 MB each |
| An attached scanned PDF, read with OCR | 3 pages a run |

Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the links of the sources to api.pagespool.com. Each file or page is downloaded once and converted in memory. If you attach a scanned PDF for it, the file waits in memory for its conversion, for at most 60 minutes. Neither the source nor its text is saved, except a Markdown file behind a download link, which waits in memory for 60 minutes and is deleted then. Anyone who has the link can download it during that time. Your question and the report are not sent. Usage records say which tool was called, when and how the call ended, with the file type and ranges of its size and page count. They don't contain the file, its name or the link.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The text comes from MarkItDown, an open-source project from Microsoft. Scans of attached PDFs are read with Docling. Docling™ is a trademark of LF Projects, LLC. Pagespool is not affiliated with Microsoft or LF Projects.
