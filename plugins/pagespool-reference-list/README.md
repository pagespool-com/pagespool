# Reference List

Give Claude your sources and get a reference list with in-text citations. A source can be a DOI, an ISBN, a PubMed ID, an arXiv ID or the link of an article or web page. Claude looks each one up in its published record and tells you which ones have none.

## What you can ask

- "Make an APA reference list from the DOI 10.1038/nature14539, the ISBN 978-0-262-03561-3 and arXiv 1706.03762."
- "Cite https://www.rfc-editor.org/rfc/rfc9110 and PubMed ID 23193287 in IEEE style."
- "Give me a BibTeX entry for 10.1126/science.1225829."

## What you get

- The list, in the order your citation style asks for
- The in-text citation for each source
- The sources that were not found, with the reason
- A note when a record looks incomplete, with what to check

The styles are APA 7, MLA 9, Chicago (author-date and notes), Harvard, IEEE, Vancouver, AMA, ACS, Nature, DIN 1505-2 and ABNT, the Brazilian standard, with the references in Portuguese. References also come as BibTeX, RIS or CSL-JSON, and entries you already have in one of those forms can be put into a style.

A reference is as good as the record behind it, so read each one before you hand in your work. A record shows that a source exists, not that it supports what you write.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. One run covers a list of up to 10 sources. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends your identifiers and links, or the entries you paste, to api.pagespool.com. Each identifier or link goes on to the sources that hold its record, such as Crossref, library catalogues and the cited website. Pagespool stores nothing of them after the call. Usage records say which tool was called, when and how the call ended. They don't contain your sources.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Lookups run on Zotero's translation-server. Zotero is a trademark of the Corporation for Digital Scholarship; Pagespool is not affiliated.
