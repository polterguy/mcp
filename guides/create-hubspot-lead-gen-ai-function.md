---
name: create-hubspot-lead-gen-ai-function
when_to_use: When the user wants an AI function that lets a chatbot or agent save a new lead/contact into HubSpot.
---

# Create a HubSpot lead-generation AI function

This AI function lets an AI chatbot or agent create a new contact (a saved lead) in HubSpot. Gather:

1. **Machine learning type** to associate the function with. Offer to list all types (`list-types`) so the user can pick one. It must exist first.
2. **Module name** where the function will be saved. Offer the type's name.
3. **Fields to save.** By default `first_name`, `last_name` and `email`, but the user can add any field HubSpot's contacts API supports.
4. **Where the HubSpot token lives**, typically a config setting. Never invent one.

Create the module if it does not exist (`create-module`), then call `generate-hyperlambda` with
`filename` `/modules/<module>/create-hubspot-contact.hl` and a prompt like this, with the user's
fields and config key swapped in:

```plaintext
Executable Hyperlambda file that saves the user as a new lead in HubSpot. Use it when the user
gives you their name and email address. It takes the mandatory "string" arguments [first_name],
[last_name] and [email], and creates a contact with them as the "firstname", "lastname" and
"email" properties by POSTing to "https://api.hubapi.com/crm/v3/objects/contacts", authorised
with the bearer token in the config setting "magic:hubspot:token". Returns the new contact's [id].
```

The prompt becomes the file's comment, which is what the AI agent reads to decide when to call
it. Once saved, it is **automatically exposed as an MCP tool** — there is no separate
registration step. When done, tell the user the type is **not vectorized**, and that they must
vectorize it (`vectorize-type`) before the RAG data takes effect.
