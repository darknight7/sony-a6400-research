# E2000001 — RAW-based histogram, zebra and RGB monitor on the ILCE-7RM4A: what the live-view pipeline already provides

- **Date:** 2026-12-25
- **Target:** ILCE-7RM4A 1.13 `av-cam.bin` (SHA-256 `44e0c17b...`, mapped at `0x635C6000`, GOT `0x6467A51C`), static analysis and QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`, `-icount`, stock firmware, no mods). No camera access.
- **Labels:** [S] static (disassembly, strings). [C] observed in QEMU. [I] inference. [O] open.
- **Builds on:** E0505 and the ISP transform catalog (CC, EC gamma, 3D LUT), E0894 and E0904 (FilmSimulations profile and hardware run on this body), E0622, E0623, E0635 and E9105 (AIF W2, RCRAW, FOPD, `CalcSdevOutSize`), E1840 and E1877 (`job_YC` WB gain strings), C22 (Codec10 timing on the Cortex-A5), E3500015 (HUD kit).

A RAW shooter wants a histogram, zebra and per-channel clipping indicators that show what the sensor recorded. The stock indicators measure the processed display image instead. This record checks two ways to get RAW-based indicators from the pipeline that already runs in live view:

1. a known, invertible display transform (a "transparent" picture style), optionally with a black-and-white preview;
2. reading data upstream of the color pipeline and computing the statistics in a mod, with its cost.

## 1. Where the stock indicators come from

| Indicator | Source on 7RM4A 1.13 | Label |
| --- | --- | --- |
| On-screen histogram | `VDF::ExecuteHistogram` (function near `0x637324A2`, file string `VdfInputCmdUpdateYuvPin.cpp`) runs in the VDF display subsystem on its YUV input pin. Other VDF strings: `[VDF]HISTGRAM Mem Alloc/Free` (near `0x63749424`), `BKID_VDF_SRVC_SET_HISTOGRAM_COMP_FREQ` (near `0x63740428`). | [S] |
| Zebra | `VdfDisplayCmdSetPanelOut::VphSetZebraCall` (near `0x6371D064`), VPH panel output, two 8-bit levels at `0xF3445120`: the display signal after the color pipeline. | [S] |
| AE luminance histogram | YDET, a configurable hardware histogram (`CUS_YDET_PASS_INSEL`, `_RGB`, `_LOG_ON`, `_GAIN`, `_OFFSET`). Its input select is not decoded. | [S], meaning [O] |
| AE/AWB block statistics | `[NSX_OPD]` CC/EC detection blocks fed by RCRAW. `[IDT]: out_opd_cc/ec.adrs` checks in `0x63B78654`, EC block-sum map `OPD_SUMMAP` read by `0x63BFA404` (`SB_CalcMultiGNo.cpp`, canvas at most 48 x 30 cells). | [S] |

So the histogram and zebra the camera draws see the image after WB, matrix, gamma, 3D LUT and any DRO. They cannot show sensor clipping per channel [I].

## 2. QEMU: what runs in live view

The run uses stock firmware. Live view is in P mode and the gdb stub counts breakpoint hits without changing state (`rsp_hitcount.py`, one pass of 182 s). Plan `gf1`: all-info screen, then two DISP presses. In the second screenshot the DISP state has no info and no histogram: the two presses did not reach the histogram screen.

| Function (7RM4A) | Hits | Note |
| --- | ---: | --- |
| `S_SetFOPD` `0x63B6D0C2` | 47 | once per FOPD cycle |
| `S_KickFOPD` (second site) `0x63B6CB1E` | 47 | kick after each set |
| `[Astra] frm_canvas` logger `0x63B5E71E` | 47 | same cycle |
| NSX_OPD PBL W0–W3 setup `0x63788DC8` | 47 | same cycle |
| `[IDT] out_opd_cc/ec.adrs` `0x63B78654` | 188 | 4 per FOPD cycle |
| `DCV::job_YC_CalcParam` (`WbgainR/G/B`) `0x6399FB54` | 188 | 4 per FOPD cycle |
| `A_KickFOPD`, `fopd_frame_canvas`, `FRM out_size`, `OPD_SUMMAP` reader, `job_YC_SetParam` | 0 | not reached in this state |
| `VDF::ExecuteHistogram`, `VphSetZebraCall` | 0 | the histogram screen and zebra were not on [C] |

Every cycle follows the same order: OPD out, YC calc, ..., Astra, `S_SetFOPD`, OPD out, `S_KickFOPD`, PBL setup [C]. The emulated rate says nothing about the camera's frame rate (`-icount`).

**PBL descriptor at the W2 setup** (run `gf2`, three hits, stack words from `r0 = sp+0x28`) [C]:
- W0 enabled: size `0x29400` (168,960 bytes), destination alternating `0xFE413E80` and `0xFE442E80` [C]. Its meaning is open.
- W1 off. The byte at descriptor `+0x30` is 0 and `+0x40` is 1. The code takes the SDEV branch: the `RCRAW AND SDEV AIF CONFLICT ERROR. W2.` message fires only when both bytes are set [S].
- W2 SDEV size `0x85200` = 545,280 bytes = **640 x 426 x 2 bytes**. That is one of the three sizes `CalcSdevOutSize` returns (640 x 360, 640 x 426, 640 x 480; E9105). 640 x 426 has the sensor's 3:2 shape [C].
- Descriptor `+0x41` is 1, so the alternative `debug_out_phy_addr` write (`0xF30317CC/D0`) is skipped on this path [S][C].
- `S_SetFOPD`'s frame contains 640/426 and 1280/852 halfword pairs, consistent with 640 x 426 and a 1280-byte stride [C].

So in QEMU's live view the firmware programs a 640 x 426 two-byte-per-pixel SDEV/Astra transfer on AIF0 W2 every FOPD cycle, without any mod [C]. QEMU does not emulate the pixel data. Two bytes per pixel fit both a 16-bit Bayer sample and YCbCr 4:2:2, so the format is open [O]. Also open [O]: whether the hardware frame is taken before black level and WB, and the destination address.

## 3. Hypothesis 1: a known display transform

**What exists.** The tables are writable live on this body: FilmSimulations rewrote EC record 28, the FC table, the CC matrix and the 3D LUT on a physical 7RM4A (E0904), with separate capture and live CC vtables (`orig_cap0 0x63B3C331`, `orig_live0 0x63DF63C5`, E0894) [S][physical, other records].

**EC record 31 on 7RM4A 1.13** (`0x63EB41FC`, PA `0x03EB41FC`, E0894) [S]:
- 96 output words (10-bit code << 6) and 9 subdivision exponents `[3,3,4,4,3,3,3,4,3]` (2^e sums to 96).
- Knot inputs run from 4 to 8192 on a 13-bit linear scale. Segment starts are 0, 32, ..., 4096, as on the a6400. The finest spacing is 4 codes at the bottom; the top segment has 8 knots 512 apart.
- Stock outputs run from code 84 at the first knot to 803, flat at the top.

A log curve written into these knots is accurate to about 0.01 EV above 1/32 of full scale. Each segment above code 32 spans at most 1 EV in 8 or 16 linear steps [I, computed from the knot layout]. Over 8 EV and 1024 codes that gives 128 codes per EV, 32 codes per EV on the 8-bit display. Each display code then maps back to an EV below the EC input's full scale [I].

**Limits found.**
- **WB.** `job_YC_CalcParam` computes `WbgainR/G/B` four times per FOPD cycle in live view [C]. Where the gains are applied relative to the EC input is not mapped [O]. If they are applied before EC, a RAW-faithful view needs unity gains in the live path only. Otherwise a channel with gain above 1 clips before the sensor does, or the reverse.
- **Matrix and 3D LUT.** An identity matrix and identity LUT are expressible (Q10 rows summing to 1024; zero LUT deltas) [S, E0505].
- **Stages not mapped on this body:** shading, DRO, NR, detail. Whether each can be neutral in live view is open [O].
- **Black-and-white preview.** The stock histogram is computed in VDF on the display YUV, after the 3D LUT [S]. A desaturating LUT therefore makes the camera's R, G and B histograms identical. The firmware has no separate store of the channel values while only Y is shown [I]. A B&W preview with RGB indicators needs the indicators from somewhere else: hypothesis 2.
- **Zebra** (VPH) compares Y only. With a known curve, its two levels map to an EV of the combined luminance, not to per-channel clipping [S][I].
- **Readout.** Live view uses a reduced sensor readout, and isolated clipped pixels do not show [I].
- The live image looks flat with a log curve, which hurts framing [I].

**Verdict.** This hypothesis is feasible as an approximate luminance indicator once the WB application point is known, and only with a log-looking live view. It is not a RAW per-channel monitor, and it cannot be combined with a B&W preview.

## 4. Hypothesis 2: statistics computed upstream

**Data.** The 640 x 426 x 2-byte SDEV/Astra frame (section 2) is the candidate. If it is Bayer before WB, each 2 x 2 quad gives R, G1, G2, B sensor values for a 160 x 106 to 320 x 213 per-channel histogram and clip map [I]. If it is YCbCr, this route gives only another processed signal [I]. The pixel format is the first thing a camera probe must settle (section 6).

**Path to the HUD.** LCC1 already runs Thumb code inside the av-cam RTOS (free tail RAM, no syscalls) and exchanges data with `im.elf` through a 16 KiB shared block (E0894 section 5, notes of 2026-12-08). A hook after the W2 frame completes could build the statistics in av-cam and publish them in such a block, without copying the frame. That is 3 x 256 bins plus clip counts, about 3 KiB. The HUD kit (E3500015) would draw them from `im.elf` [I]. Linux `/dev/mem` reads of the DRAM frame are forbidden by policy and are not a path [S].

**Cost model** [I]. On the a6400 Cortex-A5 (about 520 MHz, no NEON), Codec10 `pack-mf` does 1920 x 1080 in 25.2 ms wall time on 3 threads (C22): at most 75.6 ms of CPU, about 19 cycles per pixel for a heavier kernel. A histogram kernel needs about 4 to 5 instructions per pixel: two 32-bit loads per quad, a shift and a counter increment each. Take 5 to 19 cycles per pixel.

| Sampling | Pixels | Per frame (1 core) | at 10 Hz | at 30 Hz |
| --- | ---: | ---: | ---: | ---: |
| every pixel, 640 x 426 | 272,640 | 2.6–10.0 ms | 2.6–10 % | 7.9–30 % |
| every other quad in both axes | 68,160 | 0.66–2.5 ms | 0.7–2.5 % | 2.0–7.5 % |

A 10 Hz refresh is enough for a histogram. The 7RM4A has not been measured. The av-cam core that would run the hook and its real-time margin are open [O]. A RAW zebra cannot use the VPH zebra: it would be a clip overlay at FOPD resolution drawn by the HUD side, and its drawing cost is not estimated [O].

**Verdict.** This is the better route for a per-channel histogram, a clipping monitor and a B&W-compatible display, provided the W2 frame is Bayer before WB. The extra CPU is small with subsampling.

## 5. Recommendation

1. Settle the W2 frame format and timing with read-only probes (section 6) before writing a mod.
2. If the frame is Bayer: build an av-cam hook that computes per-channel 256-bin histograms and clip counts, and publishes them to `im.elf`. Have the HUD kit draw the "R/G/B" clip indicators (E3500015 already blinks labels at a threshold) and a histogram. Add a clip overlay as a second step.
3. Keep hypothesis 1 as the fallback, or as a complement (a B&W or flat preview), after the WB stage is mapped.

## 6. Read-only camera probes (each needs the owner's separate go-ahead)

| # | Probe | Purpose | Method and policy |
| --- | --- | --- | --- |
| P1 | AIF0 W2 registers during live view: `en`, `run`, `cuAdrs`, `size` at `0xF3002480` | confirm the 545,280-byte transfer and its DDR destination on hardware | `ro_page.c` single 4 KiB page `0xF3002000`, <= 256 B. `devmem_policy`: ALLOWED (verified on the a6400, E0755; first read on this body) |
| P2 | IDT / cRAW2 word RAM `0xF3031160..0xF30317EC`, incl. `debug_out_phy_addr` `0xF30317CC/D0` | which W2 path is live (SDEV or debug out), canvas values | `ro_page.c` page `0xF3031000`. `devmem_policy`: ALLOWED (E0755) |
| P3 | A few 256-byte samples of the W2 destination from P1, with a lens cap and then a white card | Bayer or YCbCr, bit depth, black level, before or after WB | DRAM is FORBIDDEN through `/dev/mem`. It needs a reader through an owning mapping: the LCC1 shared-block pattern, or ptrace of a process that maps it (E0298). Design that reader first, then ask |
| P4 | Live WB gain values (`job_YC` parameter block) and the live CC/EC state (CC double buffer `0x04488ED4`, record 31) | WB application point and the stock live state | process-memory read through the existing FilmSimulations or `im.elf` route. The addresses come from static work still to do |

## Reproduction

- Scripts (local, untracked): `artifacts/qemu-work/rawstats-2026-12-25/scripts/` (`pcx.py` builds the PC-relative string index, `sref.py` lists code sites per string, `tdis2.py` is a Thumb disassembler with literal annotation).
- Runs: `artifacts/qemu-work/rawstats-2026-12-25/runs/` (`gf1`/`gf2` plans, events, screenshots, `*-rsp.log`, serial). QEMU itself ran on local disk under `/home/yoshi/qemu-local/a7rm4a`.
- Hit counts: `python3 emulators/qemu-a6400/tools/rsp_hitcount.py --port 12347 --seconds 190 --bp 63b6d0c2:S_SetFOPD --bp 63788dc8:NSX_PBL_W2 ...` while `r7.sh` runs a plan with `{"hmp": "gdbserver tcp::12347"}`.
