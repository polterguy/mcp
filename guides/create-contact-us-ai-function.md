---
name: create-contact-us-ai-function
when_to_use: Adding a "contact us" / escalate-to-human tool to an AI chatbot or agent that emails a conversation summary to a support or lead-gen address.
---

# Create a contact-us AI function

A contact-us AI function lets an AI chatbot or agent escalate a conversation to human support by
emailing a summary to an address (customer service or lead generation). You need:

1. The email address to send to (not the recipient's name).
2. The module name.
3. The machine-learning type to associate the function with. It must exist first.

## Steps

1. Check whether the module exists; if not, create it with `create-module`.
2. Call `generate-hyperlambda` with the prompt below and `filename`
   `/modules/<module>/contact-us.hl`. Once saved, the file is AUTOMATICALLY exposed as an MCP
   tool and available to the machine-learning type — there is no separate registration step.
3. Remind the user the type is NOT vectorized, and must be vectorized before the RAG data takes
   effect.

The prompt becomes the file's comment, which is also what the AI agent reads to decide when to
call the function, so it says both what the file does and when to use it:

```plaintext
Executable Hyperlambda file that escalates the conversation to a human being by emailing
"[EMAIL_AS_SPECIFIED_BY_USER]". It takes the mandatory "string" arguments [name] and [email] (the
user's name and email, used as the reply-to address), and [subject] and [body]. Unless the user
says otherwise, [subject] and [body] are a summary of the current conversation.
```
