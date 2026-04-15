# FlashWise

## Git send-email validation hook

This repository includes `.githooks/sendemail-validate`, a tracked version of
Git's sample `sendemail-validate` hook with the placeholder TODO checks
implemented.

### Install

```sh
cp .githooks/sendemail-validate .git/hooks/sendemail-validate
chmod +x .git/hooks/sendemail-validate
```

### What it validates

- Cover letters must be non-empty and include a non-empty `Subject:` line.
- Each patch must apply cleanly and not introduce whitespace errors.
- Each resulting commit must have a non-empty subject line.
- Optional series-wide checks can be configured with
  `sendemail.validateSeriesCommand`.