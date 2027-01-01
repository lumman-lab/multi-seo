---
name: check
description: Check one page of the person's sites as search engines and AI crawlers read it - whether Google holds it, whether Google, Bing, OpenAI, Anthropic and Perplexity may read it, and how fast it loads - then send it to Bing, or the sitemap to Google, only after they say yes. Use when asked whether a page is indexed, why it does not show in search or AI answers, or to submit new pages.
---

# Check a page and send it

1. Read the page with `page_check`, by its full address.
2. Say what stops it, if anything: a crawler barred by robots.txt, a page Google left out or gave another address, a page an AI crawler finds no words on, a slow load. Give the fix for each in one line.
3. To send new or changed pages, ask first: name the site, the pages and the engine. Google takes the site's sitemap, Bing takes the pages themselves.
4. After the person's yes, send with `pages_submit`, one engine a call.

Where sending is off for that account, tell the person they can allow it at https://lumman.co/mcp/account/multi-seo. Where the outcome is unknown, the engine never confirmed it: say so, and send again only if the person asks.

Examples:

- "Check https://example.com/pricing: can ChatGPT, Claude, Perplexity and Google read it?"
- "Is my new post indexed yet?"
- "Send my new blog posts to Bing."
