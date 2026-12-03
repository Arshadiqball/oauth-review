# oauth-review

People reviewing redirect URIs registered for an app.

Every redirect URI is on the registration.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/oauth-review
```

Manual:

```bash
cp -r skills/oauth-review ~/.claude/skills/oauth-review
```

## Command

```bash
python skills/oauth-review/scripts/check.py check skills/oauth-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
