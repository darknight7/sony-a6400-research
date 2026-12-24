# E3500014 — HUD Test Label mod: one record mapping per process, the maps scan moved to the menu toggle, and a cost bound for the camera

- **Date:** 2026-12-24
- **Target:** ILCE-7RM4A 1.13 in QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`, `-icount shift=0,sleep=on`), stock `/usr`, Mod Loader v2 installed from the console as in E3500012. Same input files as E3500010–E3500013.
- **Labels:** [C] observed. [I] inference.
- **Builds on:** E3500013 (v2: record in a tmpfs file mapping, hook cost, record lifetime), E0758 (Cortex-A5 clock on a live ILCE-6400).

E3500013 left three items open:
- each ON added one 4 KiB read-only mapping of the record file, never unmapped;
- the last mapping listing of run `ht5` did not print before the run ended;
- the cost on the camera.

## Mod changes

- **v3: reuse the existing mapping.** Before mapping the file, the build reads `/proc/self/maps` and returns an existing mapping of the file that holds the same bytes.
  - A qualifying mapping is `r--s`, at file offset 0, and at least one record long. Its path is `/tmp_bt/mods/hud_test_label.rec`, or the same path followed by ` (deleted)` when the file was unlinked: the mapping keeps the old inode and its bytes.
  - The line parser (`htl_maps.h`) is checked on the host with constructed maps text:
    - feeding the text in chunks of every size from 1 to 300 bytes, 0 failures;
    - lines that must be rejected: private, offset not 0, too short, another path, writable, another file, a 400-character line;
    - a content mismatch on the first candidate is followed by a match on the second.
  - Build SHA-256 `102029e5f1da2815942c684de7b0ba6cb98e8df908619b70304db9767dd00272`.
- **v4: scan at the menu toggle.** v3 scanned inside the first `getRecord` call after ON, which is part of a layout build. In v4:
  - `on()` reads the maps in 4 KiB blocks and lists up to four candidate mappings. The build only compares them with its record.
  - The core calls `on()` after it has written the hooks. If another thread builds before `on()` has finished, that build scans by itself, with local buffers, and leaves `on()`'s list alone.
  - Builds:
    - v4: `2eba2a8b2defca74c5dcae6cad27aa0cc7f43461b6aea663afd5eaccecd3bace` (3,368 bytes);
    - v4 measurement build (`HTL_MEASURE`, it also logs `CLOCK_MONOTONIC` durations): `dbf1263a939c5cbcb84265afd7cf6a6244b2ed5ea69a82a3c871c2403fc7f49b`.
- [C] **Unchanged.** The hook cost is the same as v2: +5 instructions per call to another resource, +37 on the scene (Unicorn). The slot check gives 746 and 1,016 probes with 0 differences. There are still four relocated words.

## Observed in QEMU

- [C] **One mapping over every load path.** v3 (`ht7`) and v4 (`ht9`) ran the same sequence. After each step `im.elf` had exactly one mapping of the record file, and the walker found the label live at (230,210) 180×60.

  | Step | `ht9` (v4): mod log | Mapping |
  | --- | --- | --- |
  | first ON, menu exit | 0 existing mappings; record file written, mapped at `040b6000` | `040b6000 r--s` |
  | OFF/ON, menu exit (×3) | 1 existing mapping; reused at `040b6000` | the same, count 1 |
  | reload request (`reload_ok 0484a000`, new mod mapping), menu exit | reused at `040b6000` | the same, count 1 |
  | `rm` of the record file, then OFF/ON, menu exit | reused at `040b6000` | the same, now `(deleted)`, count 1; the file is not recreated |

  `ht7` (v3) gave the same table at `04853000`. The `ht5` listing was lost because one wait token was reused, so the run moved on before the output arrived. These plans give every wait a unique token, and every listing printed. In both runs the build never had to scan by itself, and no exception monitor entry or page fault appears in the serial logs of `ht7`–`ht10`.

- [C] **Where the time goes (`ht8` v3, `ht10` v4, measurement builds).** `im.elf` has 786 maps lines. Durations are `CLOCK_MONOTONIC` in the guest; at `shift=0` they are close to instruction counts (user and kernel together).

  | | v3: in the first `getRecord` call | v4: in `on()` (menu toggle) | v4: in the first `getRecord` call |
  | --- | --- | --- | --- |
  | first ON | 6.05 ms (scan 5.95 ms) | scan 6.27 ms | 0.10 ms (file written) |
  | later ON | 1.48 ms (scan 1.44 ms, stops at the match) | scan 5.18 / 5.35 ms (full list) | 0.058 / 0.062 ms (mapping reused) |

  [C] Moving the scan took the layout build from 1.5–6 ms of extra work to 0.06–0.10 ms. [I] Most of the scan time is the kernel formatting 786 maps lines: reading 4 KiB at a time instead of 256 bytes changed it little (5.2–6.3 ms against 5.95 ms).

## Cost on the camera (bound, not measured)

Nothing here ran on the camera. [I] A bound from the counts above:
- **Clock.** The ILCE-6400 (CXD90045) runs Cortex-A5 cores at about 520 MHz (E0758, live). The ILCE-7RM4A is a BIONZ X (CXD90045) body as well; its clock was not measured.
- **Per call.** The 5 added instructions include three writes to the PC: the hook's `ldr.w pc`, the taken `bne.w`, and the trampoline's `ldr.w pc`. An in-order pipeline refills after each.
  - Allowing 50 cycles per call, well above 5 instructions plus three refills, a DISP press (about 480 calls) costs at most about 24,000 cycles, or about 46 µs.
  - Idle (1.25 calls per second) costs at most about 0.12 µs per second.
- **Once per ON.**
  - The `on()` scan is 5–6 million instructions in QEMU, about 10–25 ms at 1–2 cycles per instruction. It runs in the menu toggle, where the core is already writing hooks and logs.
  - The first build after ON is 60–100 thousand instructions, about 0.1–0.4 ms.
- **Measuring it.** The measurement build already logs the real durations of the scan and the build with `CLOCK_MONOTONIC`. Running it on the camera gives the one-time costs directly. The per-call cost is below what `/proc` CPU accounting can resolve (10 ms ticks), so that part stays a bound.

## Answer

[C] The mod now keeps a single mapping of the grown record for the whole life of `im.elf`. It covers ON after OFF, reload requests, and deletion of the record file; no page or mapping is added per cycle. [C] The maps scan that makes this possible runs at the menu toggle, and the layout build pays only a 2,704-byte compare. [I] On the camera, the hook should cost no more than tens of microseconds per DISP press. The scan and build add a one-time 10–25 ms at the toggle and well under a millisecond at the next layout build.

## Not answered here

- Measured cycles on the camera (the bound above is an inference). It needs a run on hardware, which needs the owner's go.
- A record that differs from an existing mapping (for example a later mod version with another node) still gets a new file and a new mapping. That is one per distinct record, not one per ON.

## Receipts

Untracked, under `artifacts/qemu-work/hud-2026-12-24/`:
- `mod/`: the v4 sources (`hud_test_label.c`, `hud_test_label_tramp.S`, `htl_record.h`, `htl_maps.h`, `build.sh`), `host_test.c`, `host_test_maps.c`, the Unicorn checks, and `v1/`–`v3/` with the earlier sources;
- `smod3/builds/`: v3, v4 and their measurement builds;
- `smod3/runs/`: screenshots, event logs and gzipped serial logs of `ht7`–`ht10`, plus a summary of `ht9`;
- `smod3/plans/`, `smod3/checks.txt`, `smod3/sha256.txt`.
