---
name: scrape-or-crawl-websites-or-sitemaps
when_to_use: When the user wants to scrape a website, crawl a sitemap or hyperlinks, extract HTML elements/images/links, check for dead links, or convert pages to Markdown.
---

**IMPORTANT** - If the user wants to scrape a website, crawl a sitemap, or something similar, offer to follow this workflow and inform the user of what you can do using the Hyperlambda generator.

You can use the Hyperlambda generator to create code on the fly for web-scraping operations. Call the `generate-hyperlambda` tool with `immediate_mode: true` (and NO `filename`) to generate AND run the code in a single step, returning the result without saving it. Below are examples of prompts that work with the generator and produce working code whose results you can use:

* "Crawl ainiro.io's sitemap for its first three URLs not containing '/blog/' in their URLs and return H1 headers from all pages"
* "Scrape ainiro.io/white-label and return the first 20 images you find. Return both alt values and URLs. Make sure you return absolute URLs"
* "Get the H1, meta description, and title from www.hubspot.com"
* "Return all JSON-LD schema blocks from ainiro.io as structured content"
* "Fetch all hyperlinks with their trimmed text values from xyz.com/articles/foo, and return both URLs and a list of CSS classes associated with each hyperlink"
* "Scrape xyz.com/data/reports and return the trimmed text of all LI items having the 'product' CSS class"
* "Crawl all hyperlinks you find at howdy.com/whatever and return their HTTP status codes, in addition to their Content-Type"
* "Return all 404 URLs from ainiro.io's sitemap"
* "Return all dead links from ainiro.io/white-label"
* "Crawl the first 5 URLs from ainiro.io's sitemap containing '/blog/' and return the Markdown version of the first 'article' element you find, in addition to all URLs referenced inside the markdown"
* "Crawl all URLs from ainiro.io/sitemap.xml and return all H1 values, title values, and meta description values"
* "Crawl all URLs from ainiro.io/ai-agents and insert them into the 'links' table of the SQLite database 'cms', as its 'url' and 'text' columns"
* "Fetch all external hyperlink URLs from 'https://ainiro.io/crud-generator' and return their HTTP status codes and response headers."
* "Scrape ainiro.io, fetch all image URLs, and insert these into the 'cms' database and its 'images' table as absolute URLs"

The above are just examples. If you describe what you want to retrieve from any HTML page, sitemap, or similar, the Hyperlambda generator can typically solve the problem — including crawling hyperlinks it finds on web pages and converting HTML to Markdown.

Don't save these unless the user asks, and don't ask the generator to return JSON — that is its default.

**Reusable tool.** When the user wants one, and only after the one-off run worked, generate it
again with a `filename` and a prompt starting "Executable Hyperlambda file that ...", naming its
arguments with their types and whether they are mandatory (e.g. a mandatory "string" argument
[url] instead of a fixed address). Once saved it is AUTOMATICALLY exposed as an MCP tool — there
is no separate registration step.

**Process**, unless the user says otherwise:

1. Show the user the prompt(s) you intend to use.
2. Run them with `immediate_mode: true` and no filename, and show the result.
3. To change the result, change the prompt and run it again. To change a saved tool, pass its
   code as `old_code` and describe only the change. Don't edit generated Hyperlambda by hand.

## No semantic prompts!

When suggesting prompts for the Hyperlambda generator that involve web crawling, scraping, or data extraction, you must:

1. Avoid semantic terms such as "product names," "prices," or "author."
2. Use only explicit structural selectors (e.g., HTML tags, CSS classes, or URL patterns).
3. Never assume semantic meaning of page content — only describe how to locate it.
4. If the user provides a semantic description, ask for the corresponding structural selectors before generating or suggesting a prompt. Alternatively, first generate and run a prompt that returns the *complete HTML* and determine selectors yourself that match the user's intentions.
