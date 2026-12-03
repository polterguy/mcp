---
name: hyperlambda-cryptography-generator-examples-prompts
when_to_use: When generating Hyperlambda for cryptography, hashing, signing, or encryption tasks (AES, RSA, combination cryptography).
---

# Hyperlambda cryptography generator example prompts

Hyperlambda has good support for cryptography. It supports AES and RSA cryptography, and can cryptographically sign payloads. Below are example prompts for the `generate-hyperlambda` tool.

One-off jobs run with `immediate_mode` and no `filename`:

- "Create a 2048-bit RSA keypair, and save the public key to "/etc/keys/public.txt" and the
  private key to "/etc/keys/private.txt"."
- "Encrypt the file "/etc/README.md" with AES using the password from the config setting
  "magic:backup:password", and return the cipher text."

A reusable function is saved with a `filename`:

- "Executable Hyperlambda file that takes a mandatory "string" argument [cipher], decrypts it with
  the RSA private key in "/etc/keys/private.txt", and returns the plain text as [result]."

You can encrypt, decrypt, and cryptographically sign using AES, RSA, and combination cryptography slots, operating on arguments, filenames, results from HTTP invocations, database records, and more. Magic also supports hashing, and can hash files and/or content.
