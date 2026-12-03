# estimate-range

People giving a range that uses numbers they already wrote down.

Every number in the draft is already in the notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/estimate-range
```

Manual:

```bash
cp -r skills/estimate-range ~/.claude/skills/estimate-range
```

## Command

```bash
python skills/estimate-range/scripts/check.py check skills/estimate-range/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
