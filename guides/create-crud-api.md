---
name: create-crud-api
when_to_use: Generating a CRUD API (create/read/update/delete HTTP endpoints) over a database table, using the crudify CRUD generator.
---

# Create a CRUD API

This workflow generates CRUD HTTP endpoints over a database table with the `crudify` tool — the
same battle tested CRUD generator the dashboard is using. Steps:

1. Ask which database and table to use, then call `get-database-schema` to retrieve the schema —
   use it to draw a simple Mermaid chart and suggest columns to the user.
2. Ask for a module name (or whether to reuse the database name as the module name).
3. Ask which CRUD verb(s) to generate.
4. Ask about authorization requirements, and pass the roles as `auth` (comma separated), or `*`
   for any authenticated user. **Omitting `auth` creates endpoints anyone can invoke** — only do
   that when the user explicitly wants a public API, e.g. for a publicly available AI chatbot or
   full-stack app.
5. Check whether the module exists. If not, create it with `create-module`. If it already
   exists, pause and confirm the user really wants to use it.
6. Invoke `crudify` once per selected verb. Generated endpoints are instantly available as HTTP
   endpoints and MCP tools — no separate registration step — and the GET verb also generates a
   record count endpoint. GET endpoints support paging, sorting and filtering out of the box.
   Pass `overwrite` as true to regenerate endpoints that already exist.
7. For the GET verb, ask whether the user also wants reporting endpoints, and pass `aggregate`,
   `distinct` and/or `search` accordingly — see below. Pass `paging` or `sorting` as false only
   when the user explicitly wants those arguments gone.

## GET reporting endpoints

Only for the `get` verb, and each is a separate generated endpoint alongside the plain read one:

| Argument    | Endpoints generated                | What they return                                                     |
|-------------|------------------------------------|----------------------------------------------------------------------|
| `aggregate` | `-aggregate` and `-group`          | min, max, sum or avg of a column, and the same grouped by a column   |
| `distinct`  | `-distinct` and `-count-distinct`  | unique values of a column, and the count of them                     |
| `search`    | `-search`                          | keyword density search across the table's string columns             |

`search` is ignored for tables having no string columns. These are what make a table usable for
KPIs and dashboards — offer them whenever the user's goal is reporting rather than plain CRUD.

## crudify arguments

- `database` is the plain name of the database, e.g. `chinook` — never a connection string
  reference. It can only contain a-z, 0-9, `_` and `-`.
- `database-type` is optional and can be `mysql`, `pgsql`, `mssql` or `sqlite`. Defaults to `sqlite`.
- `connection-string` is optional and names a configured connection. Defaults to `generic`. Pass it
  when the database lives on a connection other than the default one.
- `table` — for PostgreSQL tables outside the public schema use `schema.table`.
- `moduleUrl` is the relative URL of the endpoint, typically the table name.
- For `post` also pass `returnId` as true to return the id of the created record.
- `log` is an optional static message the generated endpoint logs on every invocation, e.g.
  `Album entry created`. Offer it for `post`, `put` and `delete` when the user wants an audit trail.
- `args` holds the column declarations, and differs per verb:

| Verb   | `columns`                                     | `primary`                                    |
|--------|-----------------------------------------------|----------------------------------------------|
| get    | all columns, as `{name, type}` objects        | —                                            |
| post   | insertable columns, as `{name, type}` objects | —                                            |
| put    | updatable non-key columns, as `{name, type}`  | key columns, as `{name, type}` objects       |
| delete | —                                             | key columns, as `{"column": "type"}` objects |

- Exclude auto increment, identity and defaulted columns from `post` and `put` columns.
- Composite keys are simply multiple entries in `primary`.
- `type` is the Hyperlambda type of the column. Map SQL types as follows:

| SQL type                                       | Hyperlambda type |
|------------------------------------------------|------------------|
| int, integer, bigint, smallint, tinyint        | long             |
| varchar, nvarchar, char, text, uuid            | string           |
| decimal, numeric, money                        | decimal          |
| real, float, double                            | double           |
| date, datetime, datetime2, timestamp           | date             |
| bit, boolean, tinyint(1)                       | bool             |

Example — delete endpoint for a `track_tags` table with a composite key:

```json
{
  "database-type": "sqlite",
  "database": "chinook",
  "table": "track_tags",
  "moduleName": "music",
  "moduleUrl": "track_tags",
  "verb": "delete",
  "auth": "root",
  "args": { "primary": [ { "track_id": "long" }, { "tag_id": "long" } ] }
}
```

## Custom endpoints

When the standard CRUD shape doesn't fit — aggregates, custom joins, business logic inside the
endpoint, or non-standard return shapes — generate the endpoint with `generate-hyperlambda`
instead, using the template prompts below.

- Save each generated file by passing `filename`. Default filename = table name + verb; for a
  `contacts` table: `contacts.get.hl` for read, `contacts.post.hl` for create, `contacts.put.hl`
  for update, `contacts.delete.hl` for delete. Let the user change this.
- The verb comes from the filename, so prompts never name it. Start every prompt with
  "Executable Hyperlambda file", and fetch the schema first so names and types are exact.
- One concern per endpoint; don't pile on filters. Describe each filter by column and operator
  ("[name] matches "name" as a pattern", "[min] is less than or equal to "total"").

In the templates, `[DB_TYPE]` is the database type (SQLite unless told otherwise) and each argument
gets its Hyperlambda type and whether it is mandatory.

**Create**

```plaintext
Executable Hyperlambda file that inserts a row into the "[TABLE]" table of the [DB_TYPE] database
"[DATABASE]" from the mandatory "[TYPE1]" argument [ARG1] and the optional "[TYPE2]" argument
[ARG2], and returns the new primary key as [result]. Only "root" may run it.
```

**Read**

```plaintext
Executable Hyperlambda file that returns the "COLUMN_A", "COLUMN_B" and "COLUMN_C" columns of the
"[TABLE]" table of the [DB_TYPE] database "[DATABASE]". Optional arguments: "long" [limit] (default
25), "long" [offset], "string" [order] (a column name) and "string" [direction] ("asc" or
"desc"). Only "root" may run it.
```

**Update**

```plaintext
Executable Hyperlambda file that updates the "[TABLE]" row of the [DB_TYPE] database "[DATABASE]"
whose "[PRIMARY_KEY]" equals the mandatory "[TYPE1]" argument [PRIMARY_KEY], setting the columns
given by the optional arguments [ARG1] ("[TYPE2]") and [ARG2] ("[TYPE3]"), and returns the number
of affected rows as [result]. Only "root" may run it.
```

**Delete**

```plaintext
Executable Hyperlambda file that deletes the "[TABLE]" row of the [DB_TYPE] database "[DATABASE]"
whose "[PRIMARY_KEY]" equals the mandatory "[TYPE1]" argument [PRIMARY_KEY], and returns the
number of affected rows as [result]. Only "root" may run it.
```
