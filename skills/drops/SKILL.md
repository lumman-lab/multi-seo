---
name: drops
description: Find which pages of the person's sites lost the most clicks and visits between two periods, across every Google Search Console, Google Analytics and Bing account they connected, and why - a Google update, a page Google dropped, a crawler barred, the season. Use when asked why traffic, clicks or visits fell, or which site or page lost most. Changes nothing.
---

# Find what lost traffic

This skill reads and changes nothing.

1. Call `changes_find` with the period the person means and the period just before it, both as long. Leave sites out unless they name one, so every site is read. Google's figures for the last two or three days may still change, so end the period before them.
2. For a fall with no cause given, read that page with `page_check`, and the site's edits near that day with `changes_list`.
3. Where the person asks what they searched for, read `search_performance` for that site and both periods, split by query.

Answer with the largest falls first: the page, how much it lost and in which engine, and its cause. Say plainly where no cause was found, and offer one next step for each cause that has one.

Then name every account and site under unread, with why: the answer may be missing them.

Examples:

- "Which of my sites lost the most clicks last week, and why?"
- "Why did visits to example.com fall in November?"
- "Which pages lost clicks because Google dropped them?"
