# action-item-owner

People leaving a meeting with owners and dates.

Every owner is an attendee. Every due date is on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/action-item-owner
```

Manual:

```bash
cp -r skills/action-item-owner ~/.claude/skills/action-item-owner
```

## Command

```bash
python skills/action-item-owner/scripts/check.py check skills/action-item-owner/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
