# Testing

This page describes how validation is normally done in this repository.

## General Rule

Test the smallest useful scope first.

- Recipe change: test the recipe or its ptest image first.
- Image change: build the affected image.
- Wide dependency change: expect several builds or tests.

Avoid full-layer rebuilds when a narrow target is sufficient.

## Preferred VS Code Tasks

These tasks already exist in the workspace and should be preferred when they match the need:

- `Test HomeAssistant Package`
- `Test HomeAssistant Layer`
- `Test HomeAssistant PTest`
- `Test HomeAssistant Pip Check`
- `Rauc Test`

## Home Assistant Validation

For Home Assistant maintenance, the common validation flow is:

1. build the affected package image first when possible
2. use `Test HomeAssistant Package` for targeted checks
3. run `Test HomeAssistant PTest` when the package exposes ptests
4. use `Test HomeAssistant Layer` only when the change is broad enough to justify it

Operational details for the package maintenance workflow are in [Projects/HomeAssistant.md](../Projects/HomeAssistant.md).

## RAUC Automated Bundle Installation Test

The repository includes `tests/rauc-test.sh` to validate bundle installation and boot slot switching in QEMU.

### Usage

```sh
./tests/rauc-test.sh [MACHINE]
```

Supported machine values documented in the script include:

- `qemux86-64n`
- `qemuarm64-a72`

### Purpose

The test verifies that:

1. a RAUC bundle can be copied to the guest
2. installation succeeds
3. the system reboots correctly
4. the active slot changes as expected

### Output Files

The script generates output files for investigation, including:

- `rauc-status-before.txt`
- `rauc-status-after.txt`
- `rauc-info.txt`
- `qemu.log`

### Troubleshooting

- If slot detection fails, inspect `rauc-status-before.txt`.
- If boot does not complete, inspect `qemu.log`.
- Verify that the expected image and bundle were built for the selected machine.
