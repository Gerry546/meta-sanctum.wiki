# QEMU Arm64

## Primary Use

Use this target when you want Arm64 behavior without moving immediately to physical hardware.

## Example Run Command

```sh
runqemu build/tmp/deploy/images/qemuarm64-a72/sanctum-rootfs.qemuboot.conf slirp nographic
```

## Notes

- `nographic` keeps the flow simple for serial-oriented debugging
- this target is also relevant for RAUC testing because the repository test scripts support it
