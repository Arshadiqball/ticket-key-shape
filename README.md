# ticket-key-shape

People naming a ticket key.

The key looks like INV-14.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/ticket-key-shape
```

Manual:

```bash
cp -r skills/ticket-key-shape ~/.claude/skills/ticket-key-shape
```

## Command

```bash
python skills/ticket-key-shape/scripts/check.py check skills/ticket-key-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
