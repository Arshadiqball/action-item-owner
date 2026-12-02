---
name: action-item-owner
description: "Every action has an owner from the attendee list and a due date on or after today. Use when writing meeting actions, follow-ups, or a task list from a call."
license: MIT
---

# Action item owner

Every owner is an attendee. Every due date is on or after today.

This is for People leaving a meeting with owners and dates. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the attendee names and today's date. Draft only actions someone accepted.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "actions": [
    {
      "action": "Send the form copy",
      "owner": "Sam",
      "due": "2026-04-03"
    }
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

Show owner, action, and due date.

Ask: Ship it, or change it?
