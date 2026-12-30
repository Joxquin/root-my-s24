# S24 (e1s / SM-S921B) EZL1 98260 target

Firmware **S921BXXSKEZL1** (One UI 9.0 / Android 17, security patch
2026-12-05, kernel built 2026-12-07) recompiles the `6.1.162-android14-11`
kernel but keeps the symbol layout calibrated for `S921BXXSJEZK1`
(see `docs/port-98260-S921BXXSKEZL1.md`).

- The prebuilt payload `app/src/main/assets/samtimer/targets/S921BXXSKEZL1/libtimer`
  is byte-identical to the EZK1 target (464,600 B, NDK r29 / API 34,
  static aarch64). No rebuild is required.
- To rebuild from source, follow `targets/S921BXXSJEZK1/BUILD.md` with the
  constants in `offsets.h` of this directory:

```bash
python3 patch-payload.py timer_samtimer.c timer_s921b_ezl1.c
aarch64-linux-android34-clang -O2 -static -pthread -s -Wl,--build-id=none \
  -DRMS_PHYS_SCAN=1 -o libtimer timer_s921b_ezl1.c
```

## Endgame

Both endgames are confirmed on this EZL1 device:

- `umhpipe` with the 464,600 B payload → `KERNELSU_LIVE` (this is the
  app's default for the `S921BEZL1` entry). Unlike EZK1, the EZL1 kernel
  no longer silently drops UMH `kernel_execve`.
- `fake` with the small SamTimer payload → `KSU_LOADED`
  (KernelSU 3.4.2 / UAPI 5).

## Region scope (fail closed)

EUX (European SM-S921B) only. A different region with the same
`S921BXXSKEZL1` build tag can ship a different kernel; re-derive the
constants before reusing this target.
