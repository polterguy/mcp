---
name: create-auth-endpoints
when_to_use: Building a custom authentication flow with register / verify-email / authenticate endpoints backed by your own users table (rather than Magic's built-in auth).
---

# Create authentication endpoints

Creating an authentication flow means letting users register, verify their email address, and
authenticate to receive a JWT token. Registration sends a verification email containing a
cryptographically secure token (a query parameter inside a hyperlink the user clicks to confirm
their email).

> Before building this, offer the user the **Use Magic auth** workflow instead — it reuses
> Magic Cloud's built-in auth infrastructure. Only build custom endpoints if the user prefers
> their own users table.

## Database

You need a database (unless one already exists) with a `users` table (or similar) having fields:

1. username
2. password (stored as a cryptographically secure hash)
3. name
4. email
5. verified (type `INTEGER`, set to 0 on creation)

The database should have the same name as the API's module unless the user says otherwise. Use
`get-database-schema` if you don't already know the column names.

## Endpoints

You need three endpoints:

1. **Registration** — stores a new user with a hashed password, sets `verified` to 0, and sends
   a verification email. Build the verification token by hashing the `magic:auth:secret` config
   value concatenated with the user's email. Do NOT store the token — it can be regenerated from
   the email at verify time. The verification hyperlink is:
   `https://[BACKEND_URL]/magic/modules/[MODULE_NAME]/verify-email?token=TOKEN_HERE&email=EMAIL_HERE`
   Include the user's email in the link so the token can be regenerated and matched on verify.
2. **Verify-email** — accepts `token` and `email`, regenerates the hash of `magic:auth:secret` +
   email, and only if it matches updates `verified` to 1. Must be saved as an HTTP GET endpoint.
3. **Authenticate** — accepts username and password, and returns a JWT token. Only allow users
   whose email is verified to authenticate. The username in the token MUST be prefixed with the
   module's name, such as `[MODULE_NAME]:john`. Everybody can choose their own username when they
   register, and Magic's own users are identified by the username in the token too, so without the
   prefix somebody registering as `root` gets a token naming your root user.

Save each endpoint with a `filename` (via `generate-hyperlambda`); a saved endpoint is
automatically exposed as an MCP tool.

## Prompts

`[DATABASE]` is the SQLite database (say its type if it is not SQLite), `[TABLE]` the users
table, `[BACKEND_URL]` the backend URL, `[MODULE_NAME]` the module.

**Registration** (`/modules/[MODULE_NAME]/register.post.hl`):

```plaintext
Executable Hyperlambda file that takes the mandatory "string" arguments [username], [password],
[name] and [email], and inserts them into the "[TABLE]" table of the SQLite database
"[DATABASE]", with [password] stored as a cryptographically secure hash and "verified" set to 0.
It then emails [email] the link
https://[BACKEND_URL]/magic/modules/[MODULE_NAME]/verify-email?token=TOKEN_HERE&email=EMAIL_HERE
where TOKEN_HERE is the hash of the config setting "magic:auth:secret" concatenated with [email],
and EMAIL_HERE is [email]. The token is not stored.
```

**Verify-email** (`/modules/[MODULE_NAME]/verify-email.get.hl`):

```plaintext
Executable Hyperlambda file that takes the mandatory "string" arguments [token] and [email]. It
hashes the config setting "magic:auth:secret" concatenated with [email], and throws if that hash
differs from [token]. Otherwise it sets "verified" to 1 on the "[TABLE]" row of the SQLite
database "[DATABASE]" whose "email" is [email] and whose "verified" is 0 (a "long"), and throws
if there is no such row.
```

**Authenticate** (`/modules/[MODULE_NAME]/authenticate.get.hl`):

```plaintext
Executable Hyperlambda file that takes the mandatory "string" arguments [username] and
[password], and returns a JWT token with the role "guest", where the username of the token is the
text "[MODULE_NAME]:" concatenated with [username], if the "[TABLE]" row of the SQLite database
"[DATABASE]" with that "username" has "verified" 1 (a "long") and its hashed "password" matches
[password]. Otherwise it throws.
```

## Notes

- Endpoints reading the current user's own data must remove the "[MODULE_NAME]:" prefix from the
  username in the token before looking the user up in "[TABLE]".
- Do NOT ask the user for a sender email address for the register endpoint — the generated
  email code uses the server's default from-address and name.
- When you have everything you need from the user, continue the process until done.
