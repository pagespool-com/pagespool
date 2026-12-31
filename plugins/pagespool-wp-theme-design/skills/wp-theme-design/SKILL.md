---
name: wp-theme-design
description: "Use when someone wants a theme for WordPress made, changed or repaired: for a business, restaurant, shop window, blog, magazine, club or portfolio, a block theme, a child theme, a header, footer, pattern or template for WordPress, or says that a theme's code ends in a critical error or in invalid blocks, also when the mistake in the pasted code seems plain: the test site shows whether the mended theme runs. Also to go on with a theme from an earlier chat, and when they only say that they want a new WordPress website. In any language (WordPress-Theme erstellen, tema de WordPress, thème WordPress). Open it before asking anything: what is missing gets chosen. Tries the theme on a test site and hands over the ZIP. Not for other colors, fonts or CSS on a site that is online, also when it runs on WordPress (Website Customization), a new version of a page they link (Website Redesign), a page without WordPress (Animated Website Design), a plugin, an online shop, or posts and texts."
---

# WP Theme Design

`build_wordpress_theme` switches the theme on on a WordPress test site and shows its pages as a visitor sees them. Never hand over a theme that has not run there. Little said: choose and make, don't ask. **At most four runs, then an answer.**

**Make it theirs**
- One look out of their trade, not the default theme in other colors: one large thing on the first screen (a photo to the edge, a huge line, a list set like a menu), then sections that differ from each other. Real sample words of the trade: dishes with prices, dates, opening hours. No row of three equal cards.
- Two typefaces of the tool's list, one with character for the headlines, and three or four colors, all in theme.json, so that the owner changes them in one place. Buttons and links with a hover and a focus of their own.
- A block theme: `style.css` with the `Theme Name:` comment, `functions.php` that enqueues it and gives it to the Site Editor with `add_editor_style()` (WordPress does neither by itself), `theme.json` (version 3, `useRootPaddingAwareAlignments`), `templates/` (index, front-page, page, single, archive, 404), header and footer in `parts/`, each section of the start page as a pattern in `patterns/`.
- Block markup as the editor writes it: the comment's attributes and the HTML say the same. Only blocks that WordPress has, no `wp:html` for things a block can do, nothing from other servers. A child theme that sets `fontFamilies` replaces the parent's, so set one for the text too. The footer of Twenty Twenty-Five has links that lead nowhere (Shop, Events, Authors): bring a footer of your own.
- Their website has pages and posts already: `page.html` and `single.html` show the title and the content, and `404.html` says something.
- `pages` for the inner pages they need, with texts of their own, and `setup_php` for the site's name.

**Look as their customer would**
- First call: the start page at both widths. Then the inner pages, and the open menu on the phone (`steps`). What looks like a template? What is empty, narrow, cut off, hard to read on the photo?
- Read PHP ERRORS, SCREENS, BLOCKS and LOOK AT before the answer: an error, a wrong block or something wider than the phone is mended first, with `saved` and `changes`, never by sending all files again.
- They report a fault: make it happen, mend it, show it. Their old theme comes as pasted code.

**The last message:** the ZIP's link first. Then the way in: Appearance, Themes, Add New Theme, Upload Theme, on a copy of the site first if they have one. Which photos are samples and need theirs. Texts, colors and fonts are changed in the Site Editor. The sample pages and the site's name are not in the ZIP: the menu shows the pages their website has, so name the pages they still have to make in WordPress and offer the texts. A new version of a theme they have already uploaded: “Replace installed with uploaded”, and what they changed in the Site Editor stays on top. Say that it ran on the test site and not on their website. Then one question with two or three next steps that fit, such as a page for bookings or another start page.

A shop, bookings with payment or a form that sends mail need a plugin: say so and don't fake them.

Tool missing: connect Pagespool for WP Themes on this plugin's page.
