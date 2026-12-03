---
name: create-ai-agent-tool
when_to_use: When the user wants to create a reusable AI agent tool/endpoint that does database CRUD, calls 3rd-party HTTP APIs, reads files, or any other backend task.
---

# Create AI agent tools

Using the `generate-hyperlambda` tool you can generate AI agent tools. These tools can do CRUD against databases, integrate with 3rd-party HTTP web APIs, read files, and anything else Hyperlambda can do.

To create a tool, start your prompt with "Executable Hyperlambda file that ..." and name every argument with its type and whether it is mandatory, so the generator declares the tool's inputs. The prompt becomes the file's comment, which is what an AI agent reads to decide when to call the tool, so say what it does and when to use it.

Save the generated code by passing a `filename` to `generate-hyperlambda`. Once an endpoint is saved this way it is AUTOMATICALLY exposed as an MCP tool — there is no separate registration step. To generate and run code once without saving it (no tool created), call `generate-hyperlambda` with `immediate_mode: true` and no filename, and describe the job with its literal values instead of calling it a file.

For concrete prompt examples covering databases, web scraping, files, cryptography, HTTP, email, and more, consult the `example-hyperlambda-generator-prompts` and `write-generator-prompts` guides.
