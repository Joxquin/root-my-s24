# SM-S921B (Galaxy S24) EZL1 98260 target

> Status: **device-verified on EUX `S921BXXSKEZL1`** — the EZK1 prebuilt
> `libtimer` (464,600 B) reaches `KERNELSU_LIVE` via `umhpipe`.

## Target

| Item | Value |
|---|---|
| Device | SM-S921B (Galaxy S24, `e1s`, Exynos 2400, EUX) |
| Firmware | `S921BXXSKEZL1` (One UI 9.0 / Android 17, security patch 2026-12-05) |
| Kernel | `6.1.162-android14-11`, built `2026-12-07` (same banner as EZK1, rebuilt) |
| Payload | `app/src/main/assets/samtimer/targets/S921BXXSKEZL1/libtimer` (identical to `S921BXXSJEZK1/libtimer`, 464,600 B) |
| Engine | 98260 (posix-cpu-timers UAF) |
| Endgame | `umhpipe` (default for `S921BEZL1`); `fake` also observed working |

## Why the EZK1 payload works on EZL1

Samsung rebuilt the kernel for the December security patch, but kept the
symbol layout. Live addresses from `/data/local/tmp/w/service.log` on
`S921BXXSKEZL1` match `app/src/main/cpp/targets/S921BXXSJEZK1/offsets.h`
after adding the KASLR slide:

| Constant (`offsets.h`) | Slide | Predicted | Observed in log |
|---|---|---|---|
| `ANON_PIPE_BUF_OPS_STATIC` `...921ead0` | `0x30000` | `0xffffffc00924ead0` | `ops=0xffffffc00924ead0` |
| `UMH_EXEC_WORK_STATIC` `...80d45a0` | `0x30000` | `0xffffffc0081045a0` | `func=0xffffffc0081045a0` |
| `SYSTEM_UNBOUND_WQ_STATIC` `...a2eac58` | `0x30000` | phys `0x8231ac58` | `p=0x8231ac58` |
| `CRED_SITE_STATIC` `...80e5e8c` | `0x30000` / `0x20000` / `0x75000` | `site_low=0x115e8c` / `0x105e8c` / `0x5e8c` | all seen in `credscan` |
| `PANIC_ON_WARN_STATIC` `...a2eac00` | `0x170000` | `0xffffffc00a45ac00` | `target=0xffffffc00a45ac00` |
| `SELINUX_STATE_STATIC` `...a5ea4a8` | `0x170000` | `0xffffffc00a75a4a8` | `selinux_state=0xffffffc00a75a4a8` |

`cred` geometry is likewise unchanged (`req=0xb0 alloc=0xc0`,
`req=0xd0 alloc=0xd0`), and `LINEAR_MAP_BASE` still calibrates to
`0xffffff7f80000000`.

## What actually failed before this target

Without `samtimer/targets/S921BXXSKEZL1/libtimer`, the app fell back to the
generic `app/src/main/assets/samtimer/libtimer` (2,215,512 B). On EZL1 that
payload finds 5 cred candidates but never resolves their owning
`task_struct` (`hello=0 recs=5 task=0 task_recs=0` ×4 → `[-] cred leak failed`).
With the 464,600 B payload staged under the device's build tag, the same
device succeeded on the first cred attempt (`task=0xffffff88257d5dc0
task_recs=1`) and reached `KERNELSU_LIVE`.

The December kernel also does not show the EZK1 UMH exec gating: the
`umhpipe` endgame completed (`[+] umh user work=...`, `[+] umh pipe->bufs=...`,
`KERNELSU_LIVE`). A separate `fake` run with the small SamTimer payload
reached `KSU_LOADED` (KernelSU 3.4.2 / UAPI 5) on the same firmware.

## Region scope and caveats

- **EUX only.** Another region shipping `S921BXXSKEZL1` can have a different
  kernel binary; re-derive `offsets.h` before using this payload there.
- The success state parks the exploit with held zombies; reboot before
  retrying and do not force-stop the app while it is parked.
- As with UAF exploits in this family, a failed trigger can panic the
  kernel; retry after reboot.

## Files

- `app/src/main/assets/samtimer/targets/S921BXXSKEZL1/libtimer` — prebuilt payload
- `app/src/main/cpp/targets/S921BXXSKEZL1/offsets.h` — per-build constants
- `app/src/main/cpp/targets/S921BXXSKEZL1/BUILD.md` — build recipe
- `RootViewModel.kt` — `S921BEZL1` firmware entry (98260 / EUX / `umhpipe`)
