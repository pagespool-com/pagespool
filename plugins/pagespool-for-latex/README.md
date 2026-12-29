# LaTeX to PDF

Tell Claude what document you need and get it as a PDF set in LaTeX: a resume, a cover letter, a paper, a report or Beamer slides. Claude writes the source, has it compiled, and looks at the first page and the warnings before it gives you the download link. It also compiles a .tex file or a zipped project you already have, and helps with the errors LaTeX reports. You don't need a LaTeX installation.

## What you can ask

- "Write a one-page resume for an invented operations analyst and give me the PDF."
- "Compile this LaTeX project to a PDF and show me the first page: https://pagespool.com/app-static/samples/paper-project.zip"
- "Turn this LaTeX resume into a PDF: https://pagespool.com/app-static/samples/resume.tex"

The links are public samples. For a document of your own, use its public link, or paste the LaTeX code into the chat.

## What you get

- The PDF, behind a download link
- A picture of the first page and the number of pages
- What LaTeX warned about, such as a missing citation or a line that runs into the margin
- For a document Claude wrote, the complete LaTeX source, so you can change it later

Claude asks you for the facts it needs, such as employers, dates and sources. Read the document before you send it to anyone.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished PDF takes one run, and so does each new version. A call that returns no PDF uses none. If your own file or project compiles with errors, you still get the PDF, and that is a run. Plans are on the [pricing page](https://pagespool.com/pricing).

LaTeX code can be up to 256 KB, a .tex file up to 2 MB, a zipped project and the PDF up to 25 MB each. A run gets 40 seconds. The compilers are pdfLaTeX and XeLaTeX, not LuaLaTeX.

## Data

The plugin sends the LaTeX code of your document, or the link to your file, to api.pagespool.com, which downloads a linked file itself. Code, a .tex file and a downloaded project stay in memory for the call and are gone when it ends. If Claude passes on a zipped project you attached, it is saved on the server until the call ends and deleted then. The PDF waits in memory for 60 minutes behind a download link and is deleted then. Anyone who has the link can download the PDF during that time.

Usage records say which tool was called, when and how the call ended. They don't contain your document. Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Documents are compiled with [TeX Live](https://tug.org/texlive/). TeX is a trademark of the American Mathematical Society. Pagespool is not affiliated with or endorsed by the LaTeX Project, the TeX Users Group (TUG), the TeX Live team or Overleaf.
