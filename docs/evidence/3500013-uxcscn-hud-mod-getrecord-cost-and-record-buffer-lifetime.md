# E3500013 — HUD Test Label mod: cost of the getRecord hook, and when the grown record is in use

- **Date:** 2026-12-24
- **Target:** ILCE-7RM4A 1.13 in QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`, `-icount shift=0,sleep=on`), stock `/usr`, Mod Loader v2 installed from the console as in E3500012. Same input files as E3500010–E3500012 (`libObj.so` `a73444c6…`, `viewUnified2.so` `d838dd8d…`, `viewStlrec.uxc` `a62041d8…`).
- **Labels:** [C] observed. [I] inference.
- **Builds on:** E3500012 (the mod and two of its open limits), E3500011 (`getRecord`, per-DISP re-read), E0576 (reload request).

E3500012 left two limits open:
- the cost of the `getRecord` hook;
- what happens to the grown record when the core loads the mod again. The record lived in the mod's bss, and the core zeroes the bss on that reload.

This record measures the first limit, checks the second with access watchpoints, and changes the mod so that neither depends on luck.

## Mod changes (build v2)

- **Fast path.** The `getRecord` hook now enters a 4-instruction assembly stub. A call for any resource other than `0x02008027` branches straight to the trampoline, with no C frame. Only the scene goes on to the C wrapper.
- **Record outside the bss.** The grown record is written once to `/tmp_bt/mods/hud_test_label.rec` (tmpfs) and returned from a read-only shared mapping of that file. A later build compares the file with its scratch copy:
  - if they are equal, it maps the file again and does not rewrite it;
  - if they differ, it unlinks the file and creates a new one. It never truncates, so an inode still mapped by an earlier load stays intact.

  The bss now holds only the scratch copy. The core zeroing it is harmless.
- **Builds:**
  - v2: SHA-256 `643d08a3a6b81b4e16ad4f08a2d28545bf5c3199eb322b0a98d8b8425f4b43d1` (2,476 bytes);
  - v2 measurement build (`HTL_MEASURE`, the stub also counts every call in the first bss word): `5599a2a7c92418618641085ca06c301e8252be3317b183fcb37094dacfbd07a6` (2,532 bytes).
- **Checks.** Both builds relocate the same four words as E3500012. The Unicorn slot check of E3500012 gives the same result for v2: 746 and 1,016 probes, 0 differences.

## Cost of the getRecord hook

- [C] **Per call, under Unicorn.** `libObj.so` is mapped at its reference base, with the stock body after the 12 patched bytes replaced by an epilogue stub. The mod's hook is written as the core writes it. Instructions added to one call:

  | Build | Other resource | Scene `0x02008027`, record ready |
  | --- | --- | --- |
  | E3500012 (v1) | +13 | +33 |
  | v2 | **+5** | +37 |
  | v2 measurement | +10 | +42 |

- [C] **Call rate in QEMU (`ht6`, measurement build).**
  - In-guest sampling: `sample.sh` reads guest uptime and `im.elf` utime + stime from `/proc`. It then reads the counter words inside `im.elf` through `hudprobe` and a 30-line raw-syscall probe (`peek.so`).
  - Two earlier attempts printed nothing for the counters: the guest's busybox has no `cut` or `od`, and `dd` from `/proc/<pid>/mem` piped to `sed -n l` gave no output. They are kept under `failed/`.

  | Interval | `getRecord` calls | `im.elf` CPU (ticks of 10 ms) |
  | --- | --- | --- |
  | idle, 6.4 s guest time | 8 | 22 |
  | one DISP press | 477 | 18 |
  | four more DISP presses (back to no-info) | 1,718 | 61 |
  | menu open | 392 | 20 |
  | menu exit | 354 | 25 |
  | idle, 6.5 s guest time | 8 | 24 |

  The scene counter rose by one at each return to the no-display-info state (3 in total), with 3 substitutions and 0 refusals. The label was drawn each time, and no exception occurred.
- [I] **Share of CPU.**
  - v2 adds 5 instructions to each call: about 2,400 instructions for one DISP press (477 calls), against `im.elf`'s 180 ms of CPU in that interval. That is 1.8 × 10⁸ instructions at `shift=0`, where an executed instruction is 1 ns of guest time.
  - The ratio is about 1.3 × 10⁻⁵ per DISP press (v1: about 3.4 × 10⁻⁵), and about 6 instructions per idle second (1.25 calls per second).
  - This is a ratio of instruction counts, so it should hold on the camera to within the difference in cycles per instruction between the hook path and the rest of `im.elf`. That difference was not measured.
  - One-time costs at the first scene call after each ON: hashing the stock record and building the copy (2,616 + 2,704 bytes), plus up to five file system calls.

## When the grown record is in use

- [C] **Watchpoints on the E3500012 build (`ht4`).**
  - Setup: run with v1 (record in the bss at `0x0c9fd670`), label drawn.
  - The QEMU gdbstub was started from HMP. `gdb-multiarch` stopped once at `dlopen` inside `im.elf` (triggered by the walker) and set six access watchpoints on record words at `+0x000`, `+0x038`, `+0x400`, `+0x8ec` (new node), `+0x900` (its text) and `+0xa8c` (last word). Every hit logged time, pc and the word; then the guest continued.
  - Phases, with the hits per phase and who made them:

  | Phase | Hits |
  | --- | --- |
  | P0: label on screen, 25 s idle | none |
  | P1: five DISP presses, back to no-info | 29, firmware (`libObj.so`; the text word also by libc string routines) |
  | P2: 20 s idle after the rebuild | none |
  | P3: menu open, 20 s | none |
  | P4: walker with the menu open | none; 319 objects, no `PAS_ProtoSingleLineLabel` |
  | P5: OFF | none |
  | P6: ON (the core loads the mod into the same mapping), 20 s in the menu | 24 writes by the core zeroing the bss |
  | P7: menu exit | 24 writes by the mod rebuilding the record, then 29 firmware reads |
  | P8: walker | label live again at (230,210) 180×60 |

  [C] So the firmware reads the record only while it builds the layout, right after `getRecord`. It does not read it while the label is shown or while the menu is open. When the menu opens, the shooting layout and its label are already gone. Both reload paths run from the core's menu hooks (E0576), so in these runs the record was not in use when the core zeroed it.

  [I] Nothing in the firmware guarantees this, which is why v2 no longer depends on it.
- [C] **v2 over every reload path (`ht5`).**

  | Step | Core | Mod log | Mappings of the record file | Walker |
  | --- | --- | --- | --- | --- |
  | ON, menu exit | `mod_on 04ef4000` | "record file written, mapped at `040c0000`" | `040c0000 r--s` | label live, 1,425 objects |
  | menu open | — | — | — | 319 objects, no label |
  | OFF, ON, menu exit | same mapping, bss zeroed | "record file reused unchanged, mapped at `04ef6000`" | `040c0000` and `04ef6000`, same inode | label live |
  | reload request (`/tmp_bt/mlv2/reload`), menu exit | `reload_ok 05707000` (new mapping) | "record file reused unchanged, mapped at `040fc000`" | not listed: the run ended before the last listing printed | label live |

  The file stayed 2,704 bytes. No exception occurred.

## Answer

[C] The hook's cost is small: v2 adds 5 instructions per `getRecord` call, and `im.elf` makes about 430–480 calls per DISP press, about 370 per menu open or exit, and about 1 per idle second. [I] That is about 10⁻⁵ of `im.elf`'s instructions over a DISP press.

[C] The grown record is read only while a layout is being built. In the runs here it was not in use when the core reloaded the mod. [C] v2 removes the dependency anyway: every load returns the same unchanged file pages, so the zeroed bss is no longer the record.

## Not answered here

> **Update (E3500014):** the mod now keeps one mapping per process: the extra mapping per ON is gone, and the scan that finds the existing mapping runs at the menu toggle. E3500014 also gives a cost bound for the camera.

- Cycle cost on the camera, and the cost of the first-call build on a cold cache.
- Reload outside the menu. Every reload path in the loader runs from menu hooks; a future path elsewhere was not tested.
- One read-only mapping is added per ON and is never unmapped: 4 KiB of address space, no new pages. Whether that matters after very many toggles was not tested.
- The mod on a camera.

## Receipts

Untracked, under `artifacts/qemu-work/hud-2026-12-24/`:
- `mod/`: the v2 sources and `build.sh` (`HTL_CFLAGS=-DHTL_MEASURE`); `v1/` with the E3500012 sources; `uc_getrecord.py`, `gwatch.py` and `sample.sh`;
- `smod2/builds/`: both v2 builds with packer reports and disassembly;
- `smod2/runs/`: screenshots, event logs, gzipped serial logs of `ht4`–`ht6`, and the gdb log of `ht4`;
- `smod2/failed/`: the two empty-sampler attempts;
- `smod2/tools/peek.c`;
- `smod2/uc_getrecord.txt`, `smod2/uc_slots_v2.txt`;
- `smod2/sha256.txt`.
