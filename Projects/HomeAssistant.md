# Home Assistant

This page documents how the Home Assistant layer is maintained in this repository.

## Scope

The Home Assistant layer lives in:

```text
sources/meta-homeassistant/
```

The local automation for dependency parsing and upgrade orchestration lives in:

```text
scripts/homeassistant/
```

This page is the operational reference for release updates, package upgrade runs, and validation.

## Key Files And Directories

- `sources/meta-homeassistant/recipes-homeassistant/homeassistant/`
- `sources/meta-homeassistant/recipes-devtools/python/`
- `sources/meta-homeassistant/scripts/layers.json`
- `sources/meta-homeassistant/scripts/integrations.json`
- `scripts/homeassistant/ha_workflow.py`

## Main Automation Entry Point

The main entry point is:

```sh
uv run --project . python scripts/homeassistant/ha_workflow.py <stage>
```

Supported stages:

- `parse`
- `upgrade`
- `patch`
- `branch`
- `all`

## Standard Release Update Flow

The normal staged flow is:

1. create or switch to a branch in `sources/meta-homeassistant`
2. parse Home Assistant requirements for a target tag
3. upgrade matching Yocto recipes where the required version is newer
4. patch the Home Assistant recipe and test package include file
5. validate the affected package or image

### One-command flow

```sh
uv run --project . python scripts/homeassistant/ha_workflow.py all -v <ha-version> --branch <branch-name>
```

### Individual stages

```sh
uv run --project . python scripts/homeassistant/ha_workflow.py parse -v <ha-version>
uv run --project . python scripts/homeassistant/ha_workflow.py upgrade -v <ha-version>
uv run --project . python scripts/homeassistant/ha_workflow.py patch -v <ha-version>
```

## Output Artifacts

The automation stores its working artifacts next to the Home Assistant scripts:

- `scripts/homeassistant/<version>.csv`
- `scripts/homeassistant/upgraded_components_<version>.csv`
- `scripts/homeassistant/upgrade_logs/`
- `scripts/homeassistant/HA/` for the temporary Home Assistant checkout when not cleaned

## What The Stages Actually Do

### parse

- checks out the requested Home Assistant version
- reads integration manifests
- compares requirements with known Yocto recipes
- writes a summary CSV

### upgrade

- reads the parsed CSV
- determines which existing recipes need a version bump
- runs the upgrade helper per matching recipe
- writes per-package logs

### patch

- updates the Home Assistant recipe dependency versions
- renames the Home Assistant recipe file to match the selected version
- updates `integrations.inc`, removing integrations that disappeared from Home Assistant and conservatively adding new ones only when their dependency recipes exist
- updates `integrations-tests.inc`, adding newly detected tests and removing entries for integrations that no longer have tests; test entries are only kept for integrations that remain present in `integrations.inc`

## Separate Compatibility Scripts

These wrappers still exist for staged use:

- `scripts/homeassistant/parse_ha_requirements.py`
- `scripts/homeassistant/run_ha_upgrades_from_csv.py`
- `scripts/homeassistant/update_homeassistant_components.py`

Use them if you want the old split execution style.

## VS Code Tasks

Useful tasks for this workflow:

- `HomeAssistant: analyze integrations`
- `HomeAssistant: upgrade integrations`
- `HomeAssistant: patch layer from CSV`
- `HomeAssistant: full upgrade workflow`

## Validation

For validation, prefer the smallest useful scope first:

- `Test HomeAssistant Package`
- `Test HomeAssistant PTest`
- `Test HomeAssistant Layer` only for broader changes
- `Test HomeAssistant Pip Check` when dependency sanity is relevant

See [Other/Testing.md](../Other/Testing.md) for the general testing strategy.

## On-target Test Commands

When working inside a target or ptest image, these are useful commands:

```sh
cd /usr/lib/python3-homeassistant/ptest/ && bash <(sed 's/--automake//g' run-ptest)
cd /usr/lib/python3-homeassistant/ptest/ && bash <(sed 's/--automake//g' run-ptest) | grep '^FAILED'
ptest-runner python3-homeassistant | grep '^FAIL:'
```

## Practical Notes

- Blank lines inside multiline Yocto dependency strings are dangerous and should be avoided.
- The patch stage is expected to rename the Home Assistant recipe file to the requested version.
- Integration and test-package syncing is only safe against a full parse summary; if the CSV was generated with filters such as `--upgrade-only` or `--integrations-only`, those sync steps are skipped on purpose.
- Not every missing Home Assistant dependency is an upgrade candidate; some are missing recipes that need separate packaging work.
- The historical backlog of missing component tests is tracked in [HomeAssistant-Missing-Component-Tests.md](HomeAssistant-Missing-Component-Tests.md).

## Restart Checklist

If you come back to this area after time away:

1. inspect `scripts/homeassistant/`
2. inspect `sources/meta-homeassistant/recipes-homeassistant/homeassistant/`
3. confirm the target Home Assistant version
4. decide whether you are rerunning `parse`, `upgrade`, `patch`, or the full flow
5. run the narrowest useful validation task afterward
