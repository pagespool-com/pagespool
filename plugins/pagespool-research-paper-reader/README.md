# Research Paper Reader

Paste the links to research papers. Claude reads the full text, tells you what each one found and how it was tested, and puts several papers side by side in one table.

## What you can ask

- "Read these three papers and compare them: what does each one claim, how did they test it, and which one works best when you have little data? https://arxiv.org/pdf/2106.09685 https://arxiv.org/pdf/2101.00190 https://arxiv.org/pdf/2104.08691"
- "Read this paper and tell me what they really found, and what the weak points are: https://arxiv.org/abs/1706.03762"
- "Here are six papers on image recognition. Put their results in one table and tell me which two I should read in full. https://arxiv.org/abs/1512.03385 https://arxiv.org/abs/1409.1556 https://arxiv.org/abs/1905.11946 https://arxiv.org/abs/1801.04381 https://arxiv.org/abs/2010.11929 https://arxiv.org/abs/2201.03545"

## What you get

- Your question answered first, in a few sentences
- A table with the claim, the method, the data, the main result, the limits the authors name and the weak point Claude sees
- Where the papers agree, where they contradict each other and what can't be compared
- Page numbers beside the figures, so you can look them up. With more than five papers at once, Claude names the section instead
- Which paper to read in full, and which pages

## What it can't do

- Charts and pictures are not in the text, and formulas and tables can come out broken. Look up a figure in the paper before you quote it.
- A paper behind a login or a paywall can't be read, and some websites refuse the download. Attach the PDF then.
- A scan has no text of its own, so a link to one gives nothing.
- It reads the papers you name. It doesn't search for others.
- Claude judges a paper from its text. That is no peer review, and no medical advice either.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day, and one call is one run. Up to five papers take one run each, with more of them two papers share a run, and a call that fails uses none.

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
