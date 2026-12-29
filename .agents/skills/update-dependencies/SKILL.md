---
name: update-dependencies
description: Update the tooling and package dependencies of this repository, with its check commands, landing rule and known blocked updates. Use when asked to update, bump or audit dependencies here, or when a dependency update is blocked.
---

# Update dependencies

<!-- workflow: example=update-dependencies version=2026-12-29 -->

Home Assistant custom integration tested with a pip requirements file.

## System tooling updates

Python has no LTS line. CI uses Python 3.14; run the checks with the same version in a virtual environment
outside the checkout, never with the system pip.

## Package updates

1. `requirements_test.txt` holds the only pins. Follow the latest stable Home Assistant and keep exact pins.
2. `manifest.json` has no PyPI requirements; do not add any.
3. Install in the virtual environment, then verify:

   ```bash
   pip install -r requirements_test.txt
   pip check
   python -m pytest -q tests
   ```

4. Hassfest and HACS validation run in CI. Never deploy to or restart a live Home Assistant to test an update.

## Landing

Pushing to `main` runs checks and publishes nothing. A routine update that passes every check can land on
`main`; anything else goes through a pull request. Do not change the integration `version`, tag, or publish a release.

Commit as `chore(deps): ...`. Look for an open dependency pull request first and reuse it when it fits.

## Known caveats and blocked updates

Recheck every entry on each run. Remove it once the blocker is gone, and add new ones in the same change as
`- <package> <version>: blocked by <reason> (evidence, date); recheck when <condition>.`

- `hacs.json` declares Home Assistant 2024.1.0 as the minimum, but the options flow fails there because
  `OptionsFlow.config_entry` does not exist yet (2026-12-09). This is not caused by an update; raising the
  minimum is a decision for Elias.
- pytest warns that `asyncio_default_fixture_loop_scope` is not set (2026-12-28). It is harmless for now.
