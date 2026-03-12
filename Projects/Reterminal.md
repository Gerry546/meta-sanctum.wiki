# Reterminal Project

## Current Role

Reterminal is one of the main hardware-oriented targets in this repository.

## Where To Look

- repository overview: [../Home.md](../Home.md)
- build workflows: [../Other/Build-Workflows.md](../Other/Build-Workflows.md)
- architecture notes: [../Architectures/Qemu/X86-64.md](../Architectures/Qemu/X86-64.md)

## Typical Build Entry Point

```sh
source build/build-<configuration>/build/init-build-env
bitbake-config-build enable-fragment machine/<machine>
bitbake <image-target>
```

## Current Notes

- treat this as an active hardware target, not just a historical stub
- initialize the build directory with the repository's `bitbake-setup` flow before using the commands above
- if work resumes here after a break, document the exact image name, boot process, and device-specific quirks on this page
