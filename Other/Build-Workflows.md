# Build Workflows

This repository is documented around the Yocto-native workflow using `bitbake-setup` and direct BitBake commands.

## Recommended Workflow: Initialize With bitbake-setup, Build With BitBake

Use this when you want to work with the repository in the way it is currently maintained.

### Build Directory Layout

- Build directories live under `build/`
- A typical example is `build/build-homeassistant/`
- The init script is `build/build-<name>/build/init-build-env`

### Initialize A Build Directory

The repository provides a VS Code task for build environment initialization:

- `Initialize Yocto Build Environment`

Under the hood this uses BitBake setup tooling from `sources/bitbake/` together with repository-specific settings.

The underlying command is based on:

```sh
sources/bitbake/bin/bitbake-setup --setting default registry . --setting default top-dir-prefix ../ --setting default top-dir-name meta-sanctum init --source-overrides configurations/sanctum-local-overrides.json
```

### Build With BitBake

Typical usage:

```sh
source build/build-homeassistant/build/init-build-env
bitbake <target>
```

Use this workflow for both iterative work and the normal documented build path.

## Deprecated Workflow Note

`kas` is deprecated for this repository and should no longer be treated as the normal entry point in documentation or suggested commands.

## Common VS Code Tasks

Useful tasks already exist in the workspace:

- `Initialize Yocto Build Environment`
- `Build Yocto Target`
- `RunQemu Yocto Target`
- `Test HomeAssistant Package`
- `Test HomeAssistant Layer`
- `Test HomeAssistant PTest`
- `Test HomeAssistant Pip Check`

Prefer these tasks when they match what you need.

## Running In QEMU

Images are usually deployed under:

```text
build/.../tmp/deploy/images/<machine>/
```

Common `runqemu` options:

- `publicvnc`: graphical output via VNC
- `nographic`: serial console only
- `kvm`: hardware acceleration on supported hosts
- `slirp`: user-mode networking
- `ovmf`: UEFI firmware for x86 images
- `wic`: use the generated disk image

Examples are documented in the architecture pages:

- [Architectures/Qemu/X86-64.md](../Architectures/Qemu/X86-64.md)
- [Architectures/Qemu/Arm64.md](../Architectures/Qemu/Arm64.md)

## Build Validation Strategy

Validate at the smallest useful scope.

### Recipe change

Build or test the specific recipe first.

### Image or packagegroup change

Build the related image before broader testing.

### Wide dependency change

Expect more than one build or test target and be explicit about that scope.

## Where To Go Next

- For repository structure: [Repository-Layout.md](Repository-Layout.md)
- For testing: [Testing.md](Testing.md)
- For Home Assistant maintenance: [Projects/HomeAssistant.md](../Projects/HomeAssistant.md)
