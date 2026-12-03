---
name: create-python-hyperlambda-function
when_to_use: When the user wants to wrap a Python script inside an executable Hyperlambda endpoint so it can be run as a tool.
---

# Wrap a Python script in a Hyperlambda function

This lets the user wrap Python scripts inside an executable Hyperlambda file.

## Steps

1. Ask the user what the Python code should actually do.
2. Create Python code and show it to the user.
   - Return only Python 3 code.
   - Require a `main()` function and an `if __name__ == "__main__": main()` guard.
   - Require all inputs to be read from `sys.argv` and validated.
   - Require JSON output to stdout only.
3. Ask the user whether the Python code has side effects (filesystem writes, network calls, DB updates, emails, etc.).
   - If yes, ask explicitly whether the code should be executed for validation.
4. Validate the Python code by running it with `execute-python` using minimal test arguments.
   - Only execute if the user accepts validation when side effects exist.
   - If execution fails or returns stderr / a non-zero exit code, fix the code and retry.
5. Ask the user to accept the validated code.
6. Save the Python code inside `/etc/python/` with a relevant filename using `create-file`. Use `create-folder` first to ensure the folder exists.
7. Ask which module to save the wrapper in (offer `create-module`), then call `generate-hyperlambda` with a `filename` there and a prompt like the one below. Offer to restrict it to specific role(s).

```plaintext
Executable Hyperlambda file that takes a mandatory "string" argument [url] and an optional "long"
argument [limit] (default 10), runs the Python file "/etc/python/WHATEVER_FILE_NAME_HERE.py" with
[url] and [limit] as its command line arguments, in that order, and returns its output.
```

Name each argument with its type, whether it is mandatory, and its position on the command line.

Once saved it is automatically exposed as an MCP tool. Verify it by invoking it.

If the Python code returns JSON through stdout, say so explicitly in your generator prompt, e.g. "The Python code returns JSON. Make sure you return this as structured output to the caller."

**IMPORTANT** — The Python code cannot rely on importing packages. It must be standard Python code.
