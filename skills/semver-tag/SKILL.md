---
name: semver-tag
description: "The tag is v, digits, a dot, digits, a dot, digits. Use when writing this id."
license: MIT
---

# Version tag

The tag is v, digits, a dot, digits, a dot, digits.

This is for People tagging a release. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Write the id in the required shape.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "value": "v1.4.2"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the id.

Ask: Ship it, or change it?
