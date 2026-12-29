# Website Tester

Give Claude the link to your public website and find out what is broken. Claude opens it in a test browser and clicks through it like a visitor: the menu, the main buttons, a form, and the view on a phone. You get each fault with the steps to repeat it, and a list of what works.

## What you can ask

- "Test https://pagespool.com like a first-time visitor and tell me what is broken."
- "Do the menu and the main buttons on https://pagespool.com work on a phone?"
- "Test https://the-internet.herokuapp.com/broken_images and tell me which images fail to load."

Put your own link in their place. The last one is a public practice page with broken images, so you can see how a fault is reported.

## What you get

- One sentence on whether the main paths through the site work
- The faults, the worst first, each with the page, the steps to repeat it, what happened and what should have happened
- What was tested and works, and what was not tested and why

Claude asks before it sends a form, because a sent form reaches you or your team. Without your yes it fills the form in and stops there.

The test doesn't sign in, pay, order, book, create accounts or solve CAPTCHAs. Some websites refuse automated browsers and can't be tested. The report has no scores, and it doesn't measure speed, search ranking or security.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. One test session is one run. A website that fails to open uses none. A session lasts at most 15 minutes, ends after 5 minutes without a step or a click, and holds up to 150 steps, 60 page loads and 10 form submissions. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the website's address and the test's steps, with the text typed into fields, to api.pagespool.com, where a browser opens the site. The browser starts without your logins or cookies. When the session ends, it is deleted with its cookies, history and files. Usage records say which tool was called, when and how the call ended. Pagespool's logs hold no page address beyond the site's name, no page text and nothing typed.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The browser is Chromium, driven by [Playwright](https://playwright.dev/) for Python. The accessibility check, which you can ask for, is axe-core. axe-core® is a trademark of Deque Systems, Inc. Playwright is a trademark of its owner. Pagespool is not affiliated with or endorsed by the Playwright project, its owner or Deque Systems.
