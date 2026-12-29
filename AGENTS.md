# Meetnet Vlaamse Banken

Home Assistant custom integration for the Meetnet Vlaamse Banken API,
distributed through HACS.

Verify with `python -m pytest -q tests` in a virtual environment with
`requirements_test.txt` (Python 3.14). Do not change the integration
`version`, tag or publish a release unless asked.

## API

`docs/API_SCHEMA.md` describes the API and `docs/schemas/*.json` holds its
official schemas. Base changes on those, and watch for these traps:

- `GET /V2/currentData` returns an array, not `{"Values": [...]}`.
- `AvailableData` names its fields `Location` and `Parameter`, not
  `LocationID` and `ParameterID`.
- Names and descriptions are lists with one message per language. Read them
  with `extract_message()`.
- Location and parameter keys have 3 characters; an available-data key is the
  two joined together.

Before finishing work, follow the
[apply-guidelines skill](.agents/skills/apply-guidelines/SKILL.md).

Read `.agents/skills/update-dependencies/SKILL.md` before updating dependencies.
