---
name: write-generator-prompts
when_to_use: Asking the Hyperlambda Generator to create or change an endpoint, function, or snippet — i.e. any time you call generate-hyperlambda.
---

# Writing Hyperlambda Generator prompts

The prompt is the comment at the top of the file the generator writes. Write it the way a
maintainer would document the finished file: the contract, not the steps.

- **Arguments**: name, type, mandatory or not, default.
- **Resources**: database and its type, tables, columns, file paths, URLs, config keys, recipients.
- **Rules**: filters, thresholds, sort order, required role.
- **Errors**: what is rejected or thrown, and when.
- **Output**: the shape, with field names.

Mention a step only when its order or its own effect matters (a file that is kept, a log entry).

```text
Executable Hyperlambda file that takes a mandatory "string" argument named [country] and an
optional "long" argument named [limit] (default 25). It reads the "contacts" table of the
SQLite database "crm", keeping rows whose "country" equals [country], newest "created" first,
and returns each row's "id", "name" and "email". Only users in the "admin" role may run it.
```

- **Databases**: fetch the schema with `get-database-schema` first, and use the exact table
  and column names.
- **Scraping**: the generator can't see the page. Fetch it first, then name the elements,
  classes and attributes that hold the data ("the href of every A inside DIV.product"), not
  "all products".
- **Changes**: pass the current file as `old_code` and describe only the change ("add paging").
- **Verify by running it**, and always re-check auth: a dropped role check still runs fine.
