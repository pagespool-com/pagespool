# Website Review

Give Claude the link to a public web page and get a review of what a visitor sees. Claude takes one screenshot of the whole page at desktop width and one of the top of the page at phone width, looks at both, and tells you what to change first.

## What you can ask

- "Review https://pagespool.com and tell me what a first-time visitor understands."
- "How does https://pagespool.com/pricing look on a phone, and what would you fix?"
- "Look at https://pagespool.com/connectors and write me a better headline and button text."

Put your own link in their place. The page has to be public: a page behind a login shows only its login screen.

## What you get

- One sentence on what a first-time visitor understands within five seconds
- Up to five fixes, the most important first, each with the place, the problem and the new text or layout
- What is different or broken at the top of the page on a phone
- One to three things to keep

The review covers what the two pictures show. It has no scores, and it doesn't measure speed, search ranking or accessibility.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each screenshot is one run, so a full review takes two. A page gets 45 seconds to load. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the page's address and the window size to api.pagespool.com, where a browser opens the page. The picture waits in memory for 60 minutes behind a download link and is deleted then. Anyone who has the link can open the picture during that time. Usage records say which tool was called, when and how the call ended. They don't contain the address or the picture. If a page is long, Claude may also read its text with its own web fetch.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Screenshots are taken with Gotenberg's Chromium. Gotenberg is a project of its owner; Pagespool is not affiliated.
