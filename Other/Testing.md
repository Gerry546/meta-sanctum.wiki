# RAUC Automated Bundle Installation Test

This section describes how to use the `rauc-test.sh` script to automatically test RAUC bundle installation in QEMU for Meta Sanctum images.

## Purpose

The script verifies that a RAUC bundle can be installed and that the device correctly switches boot slots after an update. It is designed for automated testing in CI and local development.

## Usage

Run the script from the project root:

```sh
./tests/rauc-test.sh [MACHINE]
```

- `MACHINE`: Target machine (default: `qemux86-64n`). Supported values:
  - `qemux86-64n`
  - `qemuarm64-a72`

## Prerequisites

- Yocto build environment initialized
- QEMU images and RAUC bundle built for the target machine
- `runqemu`, `ssh`, `scp`, and `rauc` available in your `PATH`

## Test Steps

1. **Launch QEMU** for the selected machine.
2. **Wait for SSH** to become available.
3. **Copy RAUC bundle** to the guest.
4. **Detect initial booted slot** using `rauc status`.
5. **Install the bundle** via `rauc install`.
6. **Reboot the guest**.
7. **Wait for SSH** after reboot.
8. **Check booted slot** to verify slot switch.
9. **Shutdown QEMU**.

## Output Files

After running the test, the following files are generated for review:

- `rauc-status-before.txt`: RAUC status before installation
- `rauc-status-after.txt`: RAUC status after installation and reboot
- `rauc-info.txt`: Bundle information
- `qemu.log`: QEMU console output

## Example

```sh
./tests/rauc-test.sh qemuarm64-a72
```

## Troubleshooting

- If the script fails to detect the booted slot, check `rauc-status-before.txt` for details.
- Ensure QEMU images and RAUC bundles are built for the correct machine.
- Review `qemu.log` for QEMU startup issues.

---

For more details, see [`tests/rauc-test.sh`](../../tests/rauc-test.sh).
