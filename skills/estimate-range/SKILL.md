---
name: estimate-range
description: "Every number in the estimate is already in the notes. Use when writing an estimate, a range, or a rough cost."
license: MIT
---

# Estimate range

Every number in the draft is already in the notes.

This is for People giving a range that uses numbers they already wrote down. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the notes. Use only numbers that appear there.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notes": "The notes say 2 days and 4 days.",
  "draft": "The work is 2 to 4 days based on the notes."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the note it came from.

Ask: Ship it, or change it?
