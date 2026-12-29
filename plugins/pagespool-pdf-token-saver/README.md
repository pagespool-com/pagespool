# PDF Token Saver

Paste the link to a PDF and ask your question. Claude gets the text of the PDF in place of the whole file, which takes about half the tokens of an attached PDF on average. That works for a paper, a long report or several PDFs at once.

## What you can ask

- "Summarize this PDF in ten points for the owner of a small business, with the page for each point: https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf"
- "Compare these two papers in a table: what is new, the training data and the main results. https://arxiv.org/pdf/1706.03762 and https://arxiv.org/pdf/1810.04805"
- "PDFs use up my usage limit. Read this one and tell me who voted against the decision and what they wanted: https://www.federalreserve.gov/monetarypolicy/files/monetary20240918a1.pdf"

## What you get

- An answer from the text of the PDF, with page numbers when you link one PDF
- Several linked PDFs read in one go
- The text of a scan, if you attach it
- The PDF as a Markdown file to download, if you ask for one

## Where the saving comes from

Claude reads an attached PDF of up to 100 pages as text and as a picture of each page. The text alone is smaller. We measured 20 public PDFs with Claude Sonnet 5.6 on December 25, 2026: together, their text took 54% fewer tokens than the attached files. The saving was between 13% and 77% for a single PDF, and between 36% and 45% for papers set in two columns.

- Use a link, in a new chat. A PDF that you have already attached has used its tokens, and converting it saves nothing.
- Claude takes only the text from an attached PDF of more than 100 pages, so don't count on this saving there.
- Claude can open many PDF links without this plugin. In our test chats, run in Claude Code, that took about as many tokens as the plugin did. We haven't measured it in the Claude app.
- We measured no saving for web pages.
- For a PDF that you use again and again, Anthropic suggests [a project](https://support.claude.com/en/articles/9797557-usage-limit-best-practices), where reused content counts less.

## What it can't do

- Charts and pictures are not in the text, and formulas can come out broken. If you need them, attach the PDF.
- A PDF behind a login can't be read, and some websites refuse the download. Attach the file then.
- A scan has no text of its own, so a link to one gives nothing. Attach it, and Claude has it read with OCR, three pages at a time.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day, and one call is one run. Several PDFs in one call are one run, and a call that fails uses none.

| What is read | Limit |
|---|---|
| A linked PDF, as text in the chat | 20 MB |
| A long linked PDF, with page numbers | 200 pages a run, up to 20 MB |
| 2 to 10 linked PDFs | 200 pages in total, 8 MB each |
| An attached scan, read with OCR | 3 pages a run |

Claude gets up to 140,000 characters of a long PDF at once, and the rest takes another run. If the texts of several PDFs are longer than that together, you get them as a file to download. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the link or the attached file to api.pagespool.com. A linked file is downloaded once and converted in memory. An attached file waits in memory for its conversion, for at most 60 minutes. Neither the file nor its text is saved, except a Markdown file behind a download link, which waits in memory for 60 minutes and is deleted then. Anyone who has the link can download it during that time. Your question is not sent. Usage records say which tool was called, when and how the call ended, with the file type and ranges of its size and page count. They don't contain the file, its name or the link.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The text comes from MarkItDown, an open-source project from Microsoft. Scans are read with Docling. Docling™ is a trademark of LF Projects, LLC. Pagespool is not affiliated with Microsoft, LF Projects or Anthropic.
