# E2000003 — RAW statistics on the ILCE-7RM4A, third pass: hook points, CFA order and an end-to-end test inside the emulated firmware

- **Date:** 2026-12-25
- **Target:** ILCE-7RM4A 1.13 `av-cam.bin` (SHA-256 `44e0c17b...`, mapped at `0x635C6000`). Static analysis, QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`, stock firmware, live view in P mode), Unicorn 2.1.4 and an ARM cross build. No camera access.
- **Labels:** [S] static. [C] observed in QEMU or Unicorn. [I] inference. [O] open.
- **Builds on:** E2000001 (sources of the stock indicators), E2000002 (the 352 x 240 RCRAW frame on W0, its buffers and format), E0894 (7RM4A free tail RAM, LCC1 addresses), E0757 (QEMU DFE synthetic Bayer model).

E2000002 rated statistics from the RCRAW W0 frame as the most promising route to RAW-based histograms, clip counts and a clip map. It left three questions open: where to hook, which colour each sample is, and whether such a hook can run without disturbing the camera. This pass answers the first and third in the emulator and narrows the second.

**Constraint (owner, 2026-12-25):** nothing may interfere with other camera functions (tracking, AF, AE). So the hook reads and never reprograms. The SDEV route (E2000002 H2b) stays excluded, because it would break subject detection.

## 1. The FOPD cycle in live view

Run `gf7` counted breakpoint hits for 60 s in stills live view, using `rsp_hitcount`, which only reads [C]:

> **Correction (E2000004).** The `tid` values below are gdb-stub thread ids, which in QEMU are CPU cores, not RTOS tasks. `store_opd` runs on one task (the same stack, `sp` `0x60941DC8` / `0x60933DC8`) that migrates between CPUs. Read "tid 01" / "tid 04" as "the CPU it ran on in that sample". The cycle order is unaffected. The cycle length is not: the exact count in E2000004 is four VD frames per kick, not five (the counts here were limited by a hit cap). E2000004 also replaces the instruction-patch install of section 2 with a pointer hook for any hardware use.

| Site | Address | Hits | Task |
| --- | --- | --- | --- |
| `store_opd` (`store_opd_s` / `store_opd_e` / `notify_opd_e`) | `0x638276D8` | 40 (hit cap, reached at 57.5 s) | tid 04, once per VD frame |
| `S_SetFOPD` | `0x63B6D0C2` | 8 | tid 04 |
| `S_KickFOPD_2` (LR `0x639447E3`) | `0x63B6CB1E` | 8 | tid 01 |
| CC/EC RCRAW calculation | `0x6378811C` | 8 | tid 01 |
| interrupt handler e | `0x63B746E0` | 8 | once per cycle, after `S_SetFOPD` |
| interrupt handler g | `0x63B81EAC` | 24 | 2–3 per cycle, after the RCRAW calculation |
| handlers a, b, d | `0x63B6D4B4`, `0x63B6D47C`, `0x63B6D444` | 35 each | CC per-frame double buffer filler (`r8` = `0x1250`, `r9` alternating `0x6448A368` / `0x64489118`) |
| IDT handler `0x63B6D4EC`, handlers c, f, h, i, AIF end-check wrapper `0x63D2550A` (calls `0x63797FA4`), `summap` `0x63BFA404` | — | 0 | not used in stills live view |

One FOPD cycle covers five VD frames. The order is:
1. `S_SetFOPD` (tid 04), then handler e.
2. `store_opd`.
3. The kick (tid 01), which runs the NSX PBL setup (`0x63788DC8`) and programs W0.
4. The RCRAW calculation, then handler g.

The `AsyncFOPD CB W ERR` callback (`0x63B80C88`) is reached only from the two capture-time `A_KickFOPD` sites (`0x63B6AEA6`, `0x63B6B282`) [S]. It is not a live-view completion callback.

## 2. Hook points

The design needs two events: "W0 is about to fill buffer X" and "a frame has passed". It needs no completion callback. When the kick for cycle N programs W0 with buffer X, the other buffer was filled by cycle N−1. That buffer stays untouched until the kick of cycle N+1, about five VD frames later.

| Hook | Site | Task / rate | What it does |
| --- | --- | --- | --- |
| **A: kick** | entry of the NSX PBL setup `0x63788DC8` (log string `[NSX_OPD]: PBL SET_FUNC ERROR. W0.`) | tid 01, once per FOPD cycle | Reads the W0 destination `[r0+0x1C]` and size `[r0+0x14]` from the PBL parameter block. If the size is `0x29400` and the address is one of the two buffers, records `prev = cur`, `cur = dst` and `seq++`. 14–18 instructions, stores only into its own mailbox. |
| **B: frame** | entry of `store_opd` `0x638276D8` | tid 04, once per VD frame | When `seq` has changed, starts a new measurement of `prev`. Each call processes a slice of 60 lines, so a frame completes in 4 of the 5 VD frames. Publishes the result, unless a kick has changed `seq` meanwhile; such frames count as dropped. |

**Patch form** [S]: each site gets 8 bytes, `ldr.w pc, [pc, #0]` followed by the trampoline address. Both sites are 4-byte aligned. The trampoline:
1. saves `r0–r3, ip, lr` (24 bytes, keeps 8-byte alignment) and calls the C side;
2. restores the registers and runs the relocated prologue;
3. jumps back to site + 8.

Relocated prologues:
- Site A: `push.w {r4–r9, lr}; mov r4, r0; ldr r6, [pc, #0x238]`. The PC-relative load is rewritten as the absolute literal `0x00EF1740` (from `0x63789008`). The following `add r6, pc` at `0x63788DD8` stays in place, so the result is unchanged.
- Site B: `push {r4–r7, lr}; add.w r5, r0, #0x5500; adds r5, #0xEC`. Position-independent.

**Rejected candidates:**
- the IDT handler `0x63B6D4EC` and the AIF end check (`0x63797FA4`, through its wrapper `0x63D2550A`): 0 hits in live view;
- `S_KickFOPD_2` / `S_SetFOPD`: no direct callers, reached through pointers; hook A sits one level below the kick and receives the W0 parameters directly;
- handlers a/b/d: interrupt context, and they belong to the CC double buffer.

The NSX PBL setup has four callers (`0x63B6AE9A`, `0x63B6B276`, `0x63B6C948`, `0x63B6CE70`) [S]. Hook A ignores any call whose size or address does not match and counts it in `bad`, so capture-time calls are harmless.

## 3. Non-interference

- **Reads:** the two RCRAW buffers `0xFE413E80` / `0xFE442E80`, and the PBL block that hook A receives in `r0`. Nothing else of the firmware.
- **Writes:** only its own code and state in av-cam free tail RAM. Code at PA `0x04700000`, state (`0x5B24` bytes) at PA `0x04710000`; av-cam VA = PA + `0x60000000`. Both lie inside the span E0894 found zero in all dumps (`0x04686000..0x048C6000`), below LCC1 (SHM `0x04780000`, code `0x04784000`), so FilmSimulations can run at the same time. No hardware register and no firmware variable is written. SDEV, YDET, AE, AF, Astra tracking and the CC tables are untouched.
- **Added work:**
  - hook A: about 30 instructions per FOPD cycle on tid 01;
  - hook B: one 60-line slice per VD frame on tid 04, before `store_opd` runs (section 4).
- **Stack** [S]: hook B needs about 24 + 0x44 + 36 bytes on the tid 04 stack, above what `store_opd` already reserves (0x16C + 20). The headroom of that stack on the camera is [O].

## 4. Prototype and cost

The C side (freestanding, no libc, no syscalls) and the trampolines were built with GCC 15 (`-mcpu=cortex-a5 -mthumb -O2`) into one 1,292-byte blob linked at VA `0x64700000`. Algorithm:
- **Per sample:** subtract the black level of 1152 (9 x 512 / 4) with `UQSUB16` on two samples at once. Count it in one of 1024 linear bins of width 64, one bin set per CFA phase. Keep a per-halfword maximum with `USUB16` / `SEL`. A single `UQSUB16` against the clip level detects any clipped sample in a quad; only then are the four samples counted and the quad's bit set in a 176 x 120 clip map.
- **At publish time:** fold the linear bins into 3 x 128 log bins (1/8 EV each, 16 EV) labelled R, G, B by the configured CFA order. Merge the per-phase clip counts and maxima the same way. Write the result under a seqlock (odd sequence while writing).
- **CFA check:** on the first 16 lines, sum |G1 − G2| along the configured G diagonal and along the other diagonal. On a real scene the G diagonal gives the much smaller sum.

Verification [C]:
- **Host:** on synthetic RGGB frames with a clipped patch, the result matches an independent reference. Covered cases: normal cycle, buffer reused mid-frame (counted as dropped, next frame correct), malformed kicks ignored, disabled state.
- **Unicorn:** the Cortex-A5 build, loaded at its own addresses with the frame at `0xFE413E80`, gives the same 384 histogram bins and clip counts as the host reference. A memory-hook audit shows reads only from the complete buffer (`A`), and writes only to its own state and the stack.
- **Measured cost:** 185,296 instructions per 60-line slice (21,120 samples), **8.77 instructions per sample**. A whole frame costs about 0.83 M instructions, including clearing the bins and publishing. On the 520 MHz Cortex-A5 at 1.5–3 cycles per instruction, that is 0.5–1.1 ms per VD call and 2.4–4.8 ms per FOPD cycle [I]. At one FOPD cycle per 5 VD frames of 60 Hz (12 Hz), that is 3–6 % of one core [I]. Halving the slice rate or skipping every other line pair halves it. These figures are not measured on the camera.

## 5. End-to-end test inside the emulated firmware (run `rh2`)

QEMU does not model the ISP pixel stages, so nothing fills the W0 buffers in the emulator. Run `rh2` therefore used the real firmware control flow with synthetic pixels:
1. Booted to stills live view as in `gf7`, then attached the gdb stub.
2. Checked, on every CPU thread, that the 8 bytes at both sites equal `av-cam.bin`, and that the target RAM (`0x6600` bytes at the code and state addresses) is zero.
3. Wrote the blob and the configuration (RGGB, 60 lines per call, clip level 36861 − 64).
4. Wrote two different synthetic RGGB mosaics: A (levels R 6000, G 9000, B 2500, 20 x 40 clipped patch) into `0xFE413E80`, B (R 12000, G 9000, B 1500, 40 x 80 clipped patch) into `0xFE442E80`.
5. Patched both sites, after checking that no CPU's PC was inside the patched bytes, and let the guest run.

Results [C]:

| Read at | Kicks | Published | Dropped | Bad kicks | Histogram equals reference of | Clip R/G/B |
| --- | --- | --- | --- | --- | --- | --- |
| t + 30 s | 42 | 40 | 0 | 0 | buffer B | 800 / 1600 / 800 |
| t + 60 s | 84 | 83 | 0 | 0 | buffer A | 200 / 400 / 200 |
| t + 90 s | 127 | 125 | 0 | 0 | buffer A | 200 / 400 / 200 |
| t + 120 s | 169 | 168 | 0 | 0 | buffer B | 800 / 1600 / 800 |

- Every kick in live view passed the size and address check: in 169 kicks, `[r0+0x14]` was `0x29400` and `[r0+0x1C]` one of the two buffers.
- Each published result equals the Python reference of the buffer the previous kick had filled. Results alternate as the ping-pong buffers do.
- The CFA check separates the G diagonal (86,685 against 2,411,668 for scene A).
- Live view screenshots before and after installation are the same, apart from a transient stabiliser message. The serial log shows no errors after the attach, only the usual boot-time messages.

What this shows:
- the hook placement and the per-cycle buffer handover;
- the seqlock and drop logic under the real task scheduling;
- correct use of the two buffers;
- that the stock firmware keeps running its live view with both hooks installed.

What it does not show:
- camera timing (QEMU kick rate is not the camera rate);
- cache and bus behaviour of the eSRAM reads;
- that on hardware the previous W0 transfer has completed when the next kick starts [I, expected because the cycle is sequential; O on hardware];
- the RCRAW content of a real scene.

## 6. CFA order

Each RCRAW sample is a 3 x 3 same-colour sum with step 2 (E2000002). The 352 x 240 output is therefore a 2 x 2 mosaic with the same phase as the 2112 x 1584 input at its window origin. The window starts at (0, 0): the end coordinates are 2111 / 1585 with start 0 [C, E2000002].

Evidence for the colour of phase (0, 0):
- The firmware keeps its readout crops phase-aligned (E0754 keeps an a6400 open-gate window at a multiple of 4 for the Bayer phase; E0721 traced a magenta tint to a crop start on the wrong phase) [P/C, a6400, earlier records]. So the input to RCRAW starts on the same phase as the readout.
- ILCE-7RM4A raw files record an RGGB pattern from their own origin [I: not checked against this body's readout origin].
- The firmware's SDEV white-balance gains in QEMU live view are phase 0 `0x189`, phases 1 and 2 `0x100`, phase 3 `0x155` (E2000001). That makes phases 1/2 the G diagonal, and gives phase 0 the larger gain, as daylight R usually has [I, weak]. SDEV reads a different path (its clamp is 512, not 1152), so this rests on SDEV and RCRAW sharing the sensor phase.

**Conclusion: RGGB is the likely order** [I]. It is not proven, because the readout origin of live view on the body is not known.

The hook does not depend on it:
1. The G diagonal is found at run time by the CFA check. On a real scene the G1/G2 difference is far smaller than the R/B difference.
2. R against B can be settled once on the camera: point it at a saturated red or blue card and see which phase rises. The firmware's own WB gains can also be used, R being the larger gain under daylight.
3. The order is a configuration word, so a wrong guess swaps two labels and loses no data.

## 7. Synthetic sensor input to QEMU

The owner asked whether QEMU could be fed a synthetic sensor reading, and whether that would help analyse the pipeline.

**What exists.** The a6400 machine's DFE model (`cxd90045_dfe.c`, `dfe-sensor=on`, E0757) already synthesises deterministic RGGB frames into the `RdcW0` DMA (`0xFC0E1100`) from a test pattern or a PGM file. It is not wired for the 7RM4A recipe. QEMU does not emulate the ISP stages between the sensor DMA and the RCRAW, SDEV or YCbCr outputs (Head, Sig, Nr, Dev, OPD engine). It answers their registers and interrupts, so the firmware's control code runs, but no pixels flow through them.

**What it is useful for:**
- **Testing our own code end to end** — done here. Writing a mosaic into the RCRAW buffers exercises the hooks, buffer handover, seqlock and publication against the real task timing of the firmware. The next step would be an opt-in machine model in the `emulators` repository that refills both buffers from an image on each W0 kick, so that a HUD drawing the result can be checked over a changing scene. That is a model change in that repository, not here.
- **The firmware's control loops.** AE, AWB and AF read hardware statistics (YDET, OPD results, the CC OPD block). An opt-in model that returns synthetic statistics consistent with a scene would let the stock AE/AWB code be watched as it reacts (gains, WB, `CC_WhiteBalanceGain_*`). That needs the result formats of those blocks, which are only partly mapped (E2000002 section 3).

**What it is not useful for:** Sony's pixel pipeline itself: demosaic, NR, shading, the colour matrix and the LUT as computed by the hardware. QEMU does not compute them, and synthetic input cannot reveal what the hardware does to pixels. What QEMU does show is how the firmware programs those blocks: register values per stage, as E2000002 read for SDEV, RCRAW and YDET.

## 8. Next steps

**Desk.**
- Identify the remaining RCRAW words (`32`, `307`, `0x8CC`).
- Map the tid 04 stack size from its creation call.
- Size the im.elf side: SHM layout, then the HUD kit's histogram and clip-map drawing (E3500015).

**Camera** (each step needs the owner's go-ahead):
1. A test mod with only hook A and the mailbox. It confirms the kick rate and the buffer alternation on the body; it reads nothing from the frame.
2. The full statistics mod with a red/blue card, to fix the R/B phase.
3. Then the HUD.

The frame itself stays FORBIDDEN through `/dev/mem` (`devmem_policy`, `0xFE413000`). It is reached only by code in av-cam, so all frame sampling goes through the mod. Mod code belongs in `prism-loader` / `prism-mods` and is proposed there only with the owner's go-ahead.

## Reproduction

All local and untracked, in `artifacts/qemu-work/rawstats-2026-12-25/`:
- **Prototype:** `proto/` (`rawstats.c`, `rawstats.h`, `tramp.S`, `host_test.c`). Build:
  - host: `gcc -O2 host_test.c rawstats.c`;
  - ARM: `arm-linux-gnueabi-gcc -mcpu=cortex-a5 -mthumb -O2 -ffreestanding -nostdlib -fno-pic`, linked with `-Ttext=0x64700000`.
- **Unicorn harness:** `scripts/uc_rawstats.py`.
- **QEMU injector:** `scripts/rs_inject.py` (RSP over the gdb stub; writes only in the emulator).
- **Runs:**
  - `gf7` (hit counts) and `rh2` (end-to-end), in `runs/`: plans, events, logs, screenshots, serial;
  - the blob actually installed: SHA-256 `5b4818ae...`.
