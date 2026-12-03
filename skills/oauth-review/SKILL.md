---
name: oauth-review
description: "Checks that every redirect URI is on the registration. Use when reviewing an OAuth client."
license: MIT
---

# OAuth redirects

Every redirect URI is on the registration.

This is for People reviewing redirect URIs registered for an app. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "https://app.example/callback",
    "https://app.example/renew"
  ],
  "used": [
    "https://app.example/callback"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
