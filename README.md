# auth-review

People reviewing which factors a sign-in accepts.

Every factor is on the approved list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/auth-review
```

Manual:

```bash
cp -r skills/auth-review ~/.claude/skills/auth-review
```

## Command

```bash
python skills/auth-review/scripts/check.py check skills/auth-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
