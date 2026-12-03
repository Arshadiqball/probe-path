# probe-path

People naming health paths a probe may call.

Every path is on the service list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/probe-path
```

Manual:

```bash
cp -r skills/probe-path ~/.claude/skills/probe-path
```

## Command

```bash
python skills/probe-path/scripts/check.py check skills/probe-path/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
