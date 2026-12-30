# Competitor Analysis & Market Research

Paste the links to your competitors' websites, or say what your business is and where. Claude reads their pages and puts them side by side in one table: what they offer, what it costs, whom they want and what they promise.

## What you can ask

- "Give me a competitor analysis for my escape room in Utrecht. Who offers what, for how much, and what is missing?"
- "I'm opening a small coworking space in Berlin. Put six others in a table: prices, opening hours, what a desk includes and how long you are tied in."
- "Compare the plans of five time tracking tools for a team of 12: what we would pay a month and what is missing in the cheapest plan."

## What you get

- One table with a row for each competitor and a link to the page each entry comes from
- Prices in the same unit, with trial and sale prices marked
- The price range, what all of them promise and what none of the pages mentions
- An empty cell that says why it is empty: no price on the page, the site refuses programs, or not read yet

Then go on in the same chat: add more competitors, add a column such as "how to cancel", or have an offer written for your own website.

## What it can't do

- Many big shops, marketplaces and booking sites refuse programs. Claude names them and doesn't work around the refusal. The companies' own websites work better: in December 2026 we tried 60 websites of gyms, escape rooms, coworking spaces and agencies, and 50 of them came back with text.
- Prices that a page loads with JavaScript, or shows only after you pick a date, are missing.
- Pages are read from Germany. An international website can answer in German or with prices in euros.
- It reads what a company says about itself. It knows nothing about sales, visitors or how good the service is.
- It collects no names, email addresses or phone numbers of people.
- Prices change. Check the ones you rely on.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day, and reading one page is one run. A table of six competitors takes about ten runs, because many keep their prices on a second page. Claude's own web search doesn't count, and a page that can't be fetched uses no run. When the runs are used up, you keep the table, with the open cells marked.

| What is read | Limit |
|---|---|
| A web page, as text in the chat | 8 MB |

Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the addresses of the web pages to api.pagespool.com. Each page is downloaded once and converted in memory. Neither the page nor its text is saved. Your question, your own prices and the table are not sent. Usage records say which tool was called, when and how the call ended, with the file type and ranges of its size. They don't contain the page or its address.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The text comes from MarkItDown, an open-source project from Microsoft. Pagespool is not affiliated with Microsoft or Anthropic, nor with the companies whose pages are read.
