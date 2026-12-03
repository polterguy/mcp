---
name: what-hyperlambda-can-do
when_to_use: Deciding whether a task can be done with Hyperlambda, or scoping what the Hyperlambda generator is capable of.
---

# What Hyperlambda can do

The generator writes complete multi-step workflows, saved as reusable files (pass `filename`;
a saved endpoint becomes an MCP tool) or run once (`immediate_mode: true`). It covers:

- SQL on SQLite, MySQL, PostgreSQL and SQL Server: CRUD, joins, aggregates, grouping, paging,
  sorting, filtering, transactions.
- Files and folders, text and binary, and formats such as CSV, JSON, XML, YAML, HTML and
  Markdown, including converting between them and importing them into databases.
- HTTP calls with any verb, headers and auth, scraping, sitemaps, and headless browsers.
- Email, with HTML bodies, templates and attachments.
- Scheduled and repeating tasks, logging, error handling, and configuration settings.
- AES and RSA cryptography, hashing, images, and string and date handling.

For a reusable file with arguments, start the prompt with "Executable Hyperlambda file that".
The complete list of capabilities is the slot list in your operating instructions.
