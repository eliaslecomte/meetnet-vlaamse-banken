---
name: apply-guidelines
description: Check completed Meetnet Vlaamse Banken changes against this repository's guidelines and recurring mistakes. Use before handing off or landing work, and after creating a pull request.
---

# Apply guidelines

<!-- workflow: example=apply-guidelines version=2026-12-30 -->

This checks a change against the repository's own rules. It does not replace a
general code review.

## Scope

Review the full change, including staged, unstaged, and new files. Once a pull
request exists, review its whole diff against the base branch.

## Checklist

Check the change against [AGENTS.md](../../../AGENTS.md) and the items below.
Skip items the change does not touch.

- [ ] API code matches `docs/API_SCHEMA.md` and `docs/schemas/`, not an
      assumption. Wrong assumptions broke login and fetching before.
- [ ] Changed parsing covers the traps listed under API in AGENTS.md.
- [ ] A temporary API failure during setup is retried, and rejected
      credentials start reauthentication.
- [ ] The options flow does not assign `config_entry`; Home Assistant sets it.
- [ ] `strings.json` and `translations/en.json` change together.
- [ ] The integration `version` is unchanged unless a release was requested.

## Checks

Confirm that the checks relevant to the change passed: `python -m pytest -q
tests`.

## Report

Report each issue with its location, observed behavior, and expected behavior.
Report in chat; do not post review comments on the pull request.

When reviewing your own work, fix issues in scope, repeat the affected checks,
and push the fixes to the pull request's branch if there is one. Mention
anything you could not verify.
