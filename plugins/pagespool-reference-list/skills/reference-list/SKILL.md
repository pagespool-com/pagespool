---
name: reference-list
description: Makes a reference list with in-text citations from DOIs, ISBNs, PubMed IDs, arXiv IDs, article links or titles. Use whenever someone asks for citations, references, a bibliography or a works cited page, in APA, MLA, Chicago or any other style, or wants BibTeX or RIS made, converted or restyled. Says which tool fits, what to do when only a title is given, and how to spot a source that was not found or a record that is incomplete.
---

# Reference list

Look sources up in their published records and return a reference list that is ready to paste.

## Collect the sources

- A source is a DOI, an ISBN, a PubMed ID, an arXiv ID or the public https link of an article or web page.
- Send a PubMed ID as its digits alone, such as `23193287`. The tool doesn't recognize it with "PMID" and a space in front.
- If the person gives only a title, don't make up an identifier. Look the title up with web search if you have it and show what you found before you cite it. Otherwise ask for the DOI, ISBN or link.
- If no style is named, use APA 7 and say so.

## Pick the tool

- APA, MLA or Chicago author-date: `create_apa_citation`, `create_mla_citation` or `create_chicago_citation`.
- Another style (Chicago notes, Harvard, IEEE, Vancouver, AMA, ACS, Nature, DIN 1505-2, or ABNT, whose references are in Portuguese) or BibTeX, RIS or CSL-JSON output: `cite_sources` with `style` or `output`.
- References that already exist as BibTeX, RIS or CSL-JSON: `format_references`.

If the style someone needs isn't there, say so and let them choose from the list.

A free account starts with a few free runs on this connector and then has two a day, and one call is one run. Send all sources in one call, up to 10. For more than 10, say that the list takes a second call.

## Check the answer

- Compare each entry of `items` with the source the person meant. A mistyped DOI can lead to another paper.
- List every entry of `not_found` with its reason. A DOI without a record may be mistyped or invented, so ask the person to check where it came from.
- Look for gaps. Library records of books can be incomplete: ISBN 978-0-262-03384-8 comes back as "Cormen, T. H. (Ed.)", although the book has four authors.
- If a record looks incomplete, say which one, and what to check on the title page. Don't correct it silently.

Never fill a gap from memory. The person has to be able to trust that each detail comes from a record, or to see that it doesn't.

A found record shows that the source exists. It doesn't show that the source supports what the text says, so don't suggest that it does.

## Hand it over

1. The list, ready to paste, in the order the tool returned it, which is the order the style asks for.
2. The in-text citation for each source. Match `in_text` to `items`, whose order it follows, and not to the list. BibTeX, RIS and CSL-JSON come without in-text citations.
3. What was not found, and what to check.

The text output has no italics. If the style sets titles in italics, say so in one line.

## When a call fails

A failed call uses no run.

- No record for any source: go through the identifiers with the person before you call again.
- The lookup took too long: send fewer sources.
- Today's runs are used up: pass that on in one sentence and don't call again. Don't write the references from memory instead.
- The tools are missing: the person has to connect the connector on this plugin's page first.
