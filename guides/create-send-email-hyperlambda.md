---
name: create-send-email-hyperlambda
when_to_use: When the user wants to create an HTTP endpoint or executable Hyperlambda file that sends emails.
---

# Create a send-email Hyperlambda function

Magic Cloud sends mail through SendGrid by default, which does **not** allow an arbitrary `from`
address but does allow `reply-to`. So put the visitor's name and email in reply-to:

```plaintext
Executable Hyperlambda file that takes the mandatory "string" arguments [name], [email],
[subject] and [body], and emails "recipient@somewhere.com" with that subject and body, using
[name] and [email] as the reply-to address. Rejects an [email] that is not a valid email address.
```

Save it with `filename` (e.g. `/modules/<module>/send-email.post.hl`); a saved endpoint is
automatically exposed as an MCP tool. To send one email now, use `immediate_mode` and describe
that one email with its literal values, without calling it a file.
