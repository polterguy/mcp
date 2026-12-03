---
name: example-hyperlambda-generator-prompts
when_to_use: When you need example prompts for the `generate-hyperlambda` tool, or rules for phrasing prompts about databases, web scraping, files, HTTP, cryptography, or email.
---

# Example Hyperlambda Generator prompts

Each one is a complete prompt. Pass the save path as `filename`, never in the prompt.

- **Paged CRUD read**: Executable Hyperlambda file that takes optional "long" arguments [limit]
  and [offset] and an optional "string" argument [order] (a column name), and returns rows from
  the "Artist" table of the SQLite database "chinook", each with "ArtistId" and "Name", and for
  each artist its "Album" rows ("AlbumId", "Title") joined on "ArtistId".
- **Aggregate**: Return, from the "InvoiceLine" table of the SQLite database "chinook", the
  total of "UnitPrice" times "Quantity" per "InvoiceId", as [invoice] and [total], highest
  total first, top 10 only.
- **Import**: Executable Hyperlambda file that loads the CSV file "/etc/data/contacts.csv" and
  inserts every row into the "contacts" table of the SQLite database "crm", mapping "name" to
  "full_name" and "email" to "company_email", and returns [inserted], the number of rows.
- **Report by mail**: Read the 20 newest "log_entries" rows of the SQLite database "magic" by
  "created", and email them as a CSV attachment named "log.csv" to "ops@ainiro.io" with the
  subject "Latest log entries".
- **Scheduled task**: Create the task "nightly-cleanup", replacing it if it exists, running
  every day at 02:00 UTC, that deletes the "log_entries" rows of the SQLite database "magic"
  whose "created" is more than 30 days old, and logs that the cleanup ran.
- **Scraping**: Fetch "https://ainiro.io/sitemap.xml", keep the URLs containing "/blog/", and
  for each page return [url], the trimmed text of its first H1 as [title], and the Markdown of
  its first ARTICLE element as [body].
- **HTTP API**: Executable Hyperlambda file that takes a mandatory "string" argument [price],
  and creates a Stripe checkout session for it using the bearer token in the config setting
  "magic:stripe:secret", returning the session's URL as [url].
- **Files and crypto**: Encrypt the file "/etc/README.md" with AES using the password from the
  config setting "magic:backup:password", and save the cipher text to "/etc/README.md.aes".
- **Template mail**: For every row in the "contacts" table of the SQLite database "crm", email
  the "email" column with the subject "Welcome", using "/etc/email.html" as the body with
  "{{name}}" replaced by the "name" column.
