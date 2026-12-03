---
name: create-sql-ai-function
when_to_use: When the user wants to turn a specific SELECT query into a reusable AI function/tool associated with a machine learning type.
---

# Create an SQL AI function

Gather:

1. **Which database** to execute the SQL against.
2. **Database type** — `mysql`, `sqlite`, `mssql`, or `pgsql`. Default is `sqlite`.
3. **The SQL to execute** — a SELECT-type query that returns rows.
4. **Module name** where the function will be saved. The module must already exist.
5. **Machine learning type** to associate the function with. The type must already exist.
6. **Filename** to save the AI function as.
7. **Description** of the function: what it returns and when the AI agent should use it.

Then call `generate-hyperlambda` with that `filename` and a prompt like:

```plaintext
Executable Hyperlambda file that [DESCRIPTION]. It runs the following SQL against the [TYPE]
database "[DATABASE]" and returns the rows: [SQL_HERE]
```

If the SQL has parameters, name them as arguments with their types and say which are mandatory.
Once saved, the endpoint is automatically exposed as an MCP tool associated with the machine
learning type — there is no separate registration step.
