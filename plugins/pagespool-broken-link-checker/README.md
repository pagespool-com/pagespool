# Broken Link Checker

Give Claude the link to your website and get a short list of repairs for its broken links. The check reads the site page by page and requests every link, image, script and stylesheet it finds. Claude then groups what has the same cause: a dead link in the footer is one repair, even if it is on fifty pages.

## What you can ask

- "Find the broken links on https://pagespool.com and tell me what to fix."
- "Which links on the page https://the-internet.herokuapp.com/status_codes are dead?"
- "Are any images missing on https://the-internet.herokuapp.com/broken_images?"

Put your own link in their place. The last two are public practice pages with faults on them, so you can see what a repair list looks like.

## What you get

- One sentence with the numbers: pages read, addresses checked, broken links
- The repairs, those that most visitors meet first, each with the place, the problem and what to do
- The links that could not be checked, because a site such as LinkedIn refuses automated visitors
- What the check did not cover, if it stopped at a limit

Claude suggests a new address for a link only after it has opened that page. Otherwise it tells you to look for the new page yourself. It changes nothing on your website.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each check is one run. A failed check uses none. A check covers up to 200 pages and 2,000 addresses and stops after about 45 seconds, so a large website is checked one section at a time. Plans are on the [pricing page](https://pagespool.com/pricing).

The check runs no JavaScript, so it misses links that only a script puts on the page. It doesn't reach pages behind a login.

## Data

The plugin sends the address of your website or page to api.pagespool.com, which opens the pages as a visitor without an account would. The address, the links it finds and the result stay in memory for the check and are not stored. Usage records say which tool was called, when and how the call ended. They don't contain the address. To find a replacement for a dead link, Claude may also open pages with its own web fetch.

A check sends your site at most 8 requests at once and 20 a second. Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Links are checked with [Linkinator](https://github.com/JustinBeckwith/linkinator) by Justin Beckwith. LinkedIn is a trademark of its owner. Pagespool is not affiliated with either.
