---
name: latex-to-pdf
description: Use before writing or compiling LaTeX, for example when someone wants a resume, CV, cover letter, paper, thesis, report or Beamer slides as a PDF, has a .tex file or an Overleaf project to compile, or is stuck on a LaTeX error. Knows which compile tool to choose, which fonts the server has, what a misleading LaTeX error points to and which mistakes cost a free run. Not for Word documents, and not for editing or merging PDFs that already exist.
---

# LaTeX to PDF

Turn a request or an existing LaTeX source into a PDF, and give the person the source with it.

## Get the facts

Never invent facts for a resume, a letter or a paper: employers, dates, degrees, numbers, results, sources, unless the person asks for an invented example. Ask once, in one message, for what is missing, or mark each gap visibly in the document, such as "[start date]".

## Choose the tool

| Source | Tool |
|---|---|
| Code you write, or one .tex whose text is in the chat, up to 256 KB | `compile_latex_code_to_pdf` |
| Public link to a .tex file | `compile_tex_link_to_pdf` |
| Public link to a zipped project | `compile_latex_project_link_to_pdf` |
| Attached zip, or attached .tex whose text you can't read | `compile_local_latex_project_to_pdf` or `compile_local_tex_file_to_pdf`, if it takes the file |

On GitHub, use the raw link, not the page that shows the file. If an attached zip doesn't go through, ask for a public link, or put the parts into one source when there are no pictures. Anyone with a public link can read the project; say so before someone publishes a private one.

A zip with several main files is refused with `several_main_files` and their paths. Call again with `main_file`.

A free account starts with a few free runs on this connector and then has two a day. Each PDF is one run:

- The code tool refuses a source with any error. That costs no run, so fix it and call again.
- The link and attachment tools can return a PDF despite errors, with `errors` beside it. That is a run. To repair such a document, get its text, correct it and send it as code if it needs no other files.
- A PDF that compiles but looks wrong is a run too. Proofread the source before you send it. A second or third version to fix what the picture shows is fine. Before a longer series, say that each version is one run.

## Write the source

- Write one complete document. Nothing lies beside it, so never use `\includegraphics` for a file that isn't there. Draw with TikZ or pgfplots, and put a bibliography into the source with `filecontents`.
- Escape `% & # $ _ { }` in the person's text: "30%", "R&D", "C#", email addresses, file names.
- The compiler is pdfLaTeX or XeLaTeX, chosen from the packages you load. All of TeX Live is there, with BibTeX and Biber. LuaLaTeX and full shell escape are not.
- XeLaTeX finds only TeX Live's fonts by name. For Arial or Helvetica use TeX Gyre Heros, for Times TeX Gyre Termes, for Calibri Carlito.
- A run gets 40 seconds. A small pgfplots slide took 9, so many computed plots can pass the limit: lower `samples`, or plot coordinates.

## Read an error

`latex_error` comes with LaTeX's messages and line numbers. The line is where LaTeX noticed the problem, which can be far below its cause.

- "\begin{itemize} on input line 12 ended by \end{document}", or any error at the end of the document: look further up for an unescaped `%` or a missing brace. In "\item Cut costs by 30% \end{itemize}", the % turns the rest of the line into a comment, \end{itemize} included.
- A missing font: the message names TeX Live's replacement.
- A missing class, package or picture of the person's own: it needs the zipped project.

## Check before you hand it over

- `pages` fits the request. A resume asked for on one page has one page.
- The picture shows page 1 only: nothing cut off, no overlap, no stray symbols. If there are more pages, ask the person to look through them.
- `warnings` is empty. It lists undefined citations and references, missing characters, BibTeX and Biber warnings, and boxes more than 5 pt too wide or high.

If something is off, correct the source and call again. If no run is left, name the problem and give the corrected source instead of calling the PDF finished.

## Hand it over

1. The download link, which works for 60 minutes. Tell the person to save the PDF now. Anyone with the link can download it.
2. The number of pages, what you assumed and which gaps are still marked.
3. Always, for a document you wrote or corrected: the complete LaTeX source in a code block, so that it outlives the link. Offer a long one as a file.

## When it doesn't work

- Today's runs are used up: pass that on in one sentence, don't call again, and give the complete source, which also compiles in any LaTeX installation with these packages.
- The tools are missing: the person has to connect the connector on this plugin's page first.
