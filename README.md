# semver-tag

People tagging a release.

The tag is v, digits, a dot, digits, a dot, digits.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/semver-tag
```

Manual:

```bash
cp -r skills/semver-tag ~/.claude/skills/semver-tag
```

## Command

```bash
python skills/semver-tag/scripts/check.py check skills/semver-tag/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
