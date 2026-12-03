# hsts-check

People setting Strict-Transport-Security from the platform note.

The max-age is the number in the platform note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/hsts-check
```

Manual:

```bash
cp -r skills/hsts-check ~/.claude/skills/hsts-check
```

## Command

```bash
python skills/hsts-check/scripts/check.py check skills/hsts-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
