# E2000005 — RAW statistics on the ILCE-7RM4A, phase 1: the USB kit that runs `rs1_ctl` as root, tested in the emulated firmware, and the camera procedure

- **Date:** 2026-12-26
- **Target:** ILCE-7RM4A 1.13. Host tests and QEMU (`sony-a7rm4a` through `RECIPE=ilce_7rm4a`, stock firmware, guest kernel `3.0.27_nl-rt106+`). **No camera, no USB device.**
- **Labels:** [S] static. [C] observed in QEMU or a host test. [P] observed earlier on another owner's camera (cited). [I] inference. [O] open.
- **Builds on:** E2000004 (`rs1_ctl`, pointer hook, page list), E0896 (`LD_PRELOAD` stand-in in QEMU), E0898 (service gate), E0900–E0904 (USB route on a physical 7RM4A 1.13), E0895 (power switch is suspend to RAM on the ILCE-6400).

E2000004 left one gap: how to run `rs1_ctl` on the camera, one command at a time. This record adds that kit and runs the ARM `rs1_ctl` for the first time on the camera's own kernel, in QEMU. In run `p1e` of E2000004 the same writes were applied through the gdb stub.

## 1. Design

| Part | Content |
| :--- | :--- |
| `libJit.so` (17,152 B, SHA-256 `0ca228ae...`) | The unmodified constructor `tools/native_camera/mlv2/ram_kit_ilce7m3.c`, in the variant that carries an ELF. That variant ran on a physical 7RM4A in E0900 [P]. Its reader slot holds `rs1_ctl` (8,664 B, `4a9bfb3d...`, unchanged from E2000004) and its launcher slot holds `rs1_launch.sh`. |
| `rs1_launch.sh` (camera, root) | Runs from the constructor's tmpfs `/tmp_bt`. It verifies the pinned SHA-256 of `rs1_ctl`, runs `check` (read-only), then waits for requests. |
| `rs1_usb.py` (host) | `plan` (offline), `probe`, `start`, `status`, `finish`. USB access needs `--camera`. It imports `tools/research/jiritsu_ram_install.py` without changing it. |

- **No Mod Loader.** The kit does not attach to `im.elf`, does not freeze threads and adds no menu hook. The library is still loaded into `im.elf` by the firmware, as on every run of this route.
- **One upload.** Everything fits in one `SET_FILE2`, so there are no archive chunks.
- **No automatic write to av-cam.** `install`, `disable` and `uninstall` run only on a host request.
- **Requests.** The host writes `rs1/req` (`<seq> <command>`), then `rs1/go`. The launcher accepts only the last sequence number + 1 and five fixed words, so a repeated or damaged USB write cannot run a command twice. If the first `check` failed, it refuses `install` on its own.
- **Host gates.** `start` stops unless `check` prints `READY TO INSTALL`, then waits for the typed word `INSTALL`. `finish` waits for `UNINSTALL`. Any other input, or 5 minutes without input, sends nothing. A write command is never retried.

## 2. Tests

| Test | Result |
| :--- | :--- |
| Simulated session: the real launcher under busybox, host build of `rs1_ctl`, fake `/dev/mem` | 16/16 pass [C]: declined pause leaves memory unchanged; resume in a new session; repeated, out-of-order and unknown requests ignored; cable lost between `req` and `go` runs nothing; wrong header, foreign pointer, used tail RAM and altered `rs1_ctl` all refused; exactly one install and one uninstall executed. |
| Host program with a fake USB stack that records the commands | 6/6 pass [C]: `libJit.so` is deleted right after the upload and also when the upload fails; a declined pause sends no request; every session ends with unmount and stop. |
| QEMU run `rs1u1`: install during live view | See below [C]. |
| QEMU run `rs1u2`: install before the shooting screen is opened, then `disable` | See below [C]. |

In QEMU the constructor is fired with `LD_PRELOAD`, and requests are written from the console. The Jiritsu transport itself is not emulated.

| | `rs1u1` | `rs1u2` |
| :--- | :--- | :--- |
| `check` | READY, 0 / 0 non-fill words | READY, 0 / 0 non-fill words |
| `install` | rc 0, GOT `64700001` | rc 0, GOT `64700001` |
| Counters | 337 frames, 85 changes, 0 bad | 611 frames, 154 changes, 0 bad |
| Interval histogram | 83 in bin 4, 1 in bin 1 (first partial cycle) | 152 in bin 4, 1 in bin 2 (first partial cycle) |
| Second `install` | refused, rc 2 | not tried |
| `disable` | not tried | calls 672 → 764 while frames stay at 641 |
| `uninstall` | calls stay at 402 over 4 s of guest time | rc 0; `check` afterwards refuses, as designed |

- The counter advances about 30 frames per second of guest time, 4 frames per FOPD cycle, as in E2000004.
- The serial logs contain no kernel Oops. `/etc/ld.so.preload` stays absent and the `/setting` manifest is unchanged.
- The live-view screenshots match, byte for byte, images of earlier runs without the hook. Two variants of the same screen occur, and both also occur in stock runs.
- In `rs1u2` the frame message was already running before the shooting screen was opened (33 frames in 1 s). An install with no frames flowing was therefore **not** tested.

## 3. What is written where

| Where | What | Removed by |
| :--- | :--- | :--- |
| av-cam RAM | the three targets of E2000004: two free tail pages and one GOT word | `uninstall` (GOT word), battery pull (all) |
| tmpfs `/tmp_bt` | launcher, `rs1_ctl`, receipt | battery pull |
| **internal flash**, `/tmp/jiritsu/libJit.so` | the firmware itself stores the uploaded library there before loading it; the host deletes it at once | `FILE_DELETE2`; residue may stay in free blocks (E0811) |

"RAM-only" therefore means that nothing persistent is left installed. It does not mean zero flash writes. The same short flash write happened on every E0900–E0904 run [P]. **It is not covered by the two deviations approved for E2000004 and needs its own go-ahead.**

## 4. Camera procedure (not run; each session and each typed word needs the owner's go-ahead)

### 4.1 Preparation, no camera

1. Install the missing host parts: the Python package `libusb_package` and a Sony-PMCA-RE checkout. If the host is a virtual machine, pass through both USB identities, `054c:0d9d` (mass storage) and `054c:0336` (service mode), because the camera changes identity.
2. `rs1_usb.py plan` must print `camera_ready_host: true` and `libJit.so` SHA-256 `0ca228ae...`.

### 4.2 Camera state

- Firmware 1.13, charged battery, **memory cards removed**, stills mode, USB Connection = Mass Storage.
- Power Save Start Time at its longest value. The power switch and power save suspend to RAM, so the hook would survive them, and resume with the hook installed is untested.
- Remove the battery for 10 s, then start the camera.

### 4.3 Steps

Commands run from the repository root as `venv/bin/python <kit>/rs1_usb.py <command> --camera --out <dir>`; `probe` needs no `--out`.

| # | Action | Continue only if |
| :--- | :--- | :--- |
| 1 | `probe` | `jiritsu_mount_ok: true` |
| 2 | Unplug, switch off, remove the battery 10 s, restart, check that the camera works normally, reconnect | normal behaviour |
| 3 | `start`, read the `check` output at the pause | five `OK` lines, GOT `stock`, `0 / 0 non-fill words`, `READY TO INSTALL` |
| 4 | Type `INSTALL` | `INSTALLED`, then a `status` without "hook not installed" |
| 5 | Unplug. Use live view for 1–2 minutes: half-press, AF, exposure changes. No movie, no menu work | normal behaviour |
| 6 | Reconnect, `finish`, read `status` at the pause | record the counters whatever they are |
| 7 | Type `UNINSTALL` | `UNINSTALLED`, then "hook not installed" |
| 8 | Unplug, switch off, wait for the access lamp, **remove the battery 10 s** | normal start |

Stopping after step 3 is a complete read-only test: only `check` has run.

### 4.4 Stop rules

- **Any refusal, error or missing answer:** send nothing else. Unplug, switch off, remove the battery. Keep the transcript.
- **Freeze, reboot, black or disturbed live view, unusual AF or exposure:** remove the battery at once. Do not try to uninstall first.
- **USB lost after `INSTALL`:** the hook may be active. Remove the battery rather than guess.
- **`NOT FREE` or a foreign pointer:** the design assumption is wrong on this body. Do not work around it.
- Do not repeat a run after an unexplained result.

### 4.5 Expected counters

`bad` is 0, `frames` grows at the live-view rate, and one histogram bin dominates. Which bin it is on the camera is the question; QEMU gives 4. A non-zero `bad`, or no dominant bin, means the W0 word is not usable as it is and phase 2 must not start.

## 5. What only the camera can settle [O]

- Whether the service session opens on this body. It worked on another 7RM4A 1.13 [P]. It is the only brick-adjacent step (E0898).
- Cache behaviour of `/dev/mem` without `O_SYNC`. QEMU does not model caches, so the runs above say nothing about it. The project's camera-proven colour mods and LCC1 open `/dev/mem` **with** `O_SYNC`, so this mode has no hardware precedent.
- Whether the tail pages are free. QEMU leaves them zero; a camera should show `0xAAAAAAAA`.
- Stack headroom of the frame task, real timing, and the FOPD cadence.
- Resume from suspend with the hook installed, and an install while no frames flow.
- Whether a request written over `SET_FILE2` in a second session reaches the launcher. Reading files again in a later session is indicated by the stale receipts of E0902 [P]; this write path was not tried.

## 6. Correction to the map of E2000004

Claim C2000010 was written under a misspelled table name (`[[claims]]`) with an unknown status, so the generated map silently omitted it. It is now a regular `verified-offline` claim. Its text is unchanged.

## 7. Receipts (local, not committed)

`artifacts/qemu-work/rawstats-2026-12-25/`:
- `proto/phase1-usb/`: `rs1_launch.sh`, `rs1_usb.py`, `build.sh`; output in `phase1-usb-build/`.
- `scripts/`: `test_rs1_usb.py`, `test_rs1_usb_wire.py`.
- `runs/`: `rs1u1` and `rs1u2` plans, events, gzipped serial logs and screenshots.
