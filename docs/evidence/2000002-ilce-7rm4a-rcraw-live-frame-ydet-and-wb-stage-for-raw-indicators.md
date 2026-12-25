# E2000002 — RAW-based indicators on the ILCE-7RM4A, second pass: the 352 x 240 RCRAW live frame, the WB stage, YDET and a measured histogram kernel

- **Date:** 2026-12-25
- **Target:** ILCE-7RM4A 1.13 `av-cam.bin` (SHA-256 `44e0c17b...`, mapped at `0x635C6000`), static analysis, QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`, stock firmware, live view in P mode) and Unicorn. No camera access.
- **Labels:** [S] static. [C] observed in QEMU or Unicorn. [I] inference. [O] open. [P] physical, from an earlier record.
- **Builds on:** E2000001 (sources of the stock indicators, the SDEV frame is YCbCr), E0755 (a6400 live register readback), E0796 (7M3 IDT readback), E2786 (DMM grant at `0xFE413E80`), C22 (Codec10 timing), E3500015 (HUD kit).

E2000001 found that the 640 x 426 SDEV frame on W2 is YCbCr and cannot carry sensor channels. This pass looks at what else the live pipeline offers for RAW-based indicators. It then rates the two hypotheses again.

## 1. The RCRAW live frame on W0

**Geometry** [C]:
- Every FOPD cycle in live view, the NSX_OPD PBL setup enables AIF W0 with `0x29400` bytes into one of two buffers, `0xFE413E80` and `0xFE442E80` (E2000001 section 2).
- The CC/EC RCRAW calculation (`0x6378811C`, run `gf4`) works on a 2112 x 1584 input (`0x0840`, `0x0630`) with a step pair of 2, 2. Its output is 352 x 240 (`0x0160`, `0x00F0`).
- 352 x 240 x 2 bytes = `0x29400`, the W0 transfer size.

**Register record** [C]: HMP `xp` of the IDT/RCRAW word RAM in run `gf5` reads `0xF30317C0` = `0xFE413E80` and `0xF30317C8` = `0x016000F0` (352 x 240). The ILCE-7M3 in QEMU showed the same values (E0796).

**Memory.** The buffer pair is DMM unit `0x80020500`: one grant of `0x5E000` bytes at `0xFE413E80` under root `0xC` (`0xFE000000`, E2786). That is two buffers of `0x2F000` each, of which the frame uses `0x29400` [S]. av-cam's `arch_phys_to_va` maps `[0xFE000000, 0xFF000000)` onto itself, so code running in av-cam can read the frame at its physical address (the eSRAM window) [S]. On a physical a6400 in Movie live view, a PQD read channel ran at `0xFE415680`, inside the same grant (E0755) [P, a6400].

**Format.** The RCRAW parameter writer `0x63798414` programs one of four register sets in the OPD engine page (`0xF3020D40`, `0xF3020E40`, `0xF3020F40`, `0xF3020724`; table `0x63E73F2C`). Fields [S]:
- `+0x04`: two 6-bit fields;
- `+0x08`: a 4-bit field at bit 8 and a 3-bit field;
- `+0x00` and `+0x10..+0x24`: seven words;
- `+0x28` and `+0x2C`: 14-bit pairs;
- `+0x30`: one more word.

In QEMU live view the firmware writes these register values (run `gf6`, parameter block at the caller's `sp+0x50`, three identical calls; `+0x00` is 0) [C]:

| Field | Value | Reading |
| --- | --- | --- |
| `+0x28` pair | 2, 2 | step between same-color samples (CFA period) |
| `+0x04` pair | 3, 3 | samples added per axis: 3 x 3 same-color pixels per output; 2112 / (2 x 3) = 352 |
| `+0x08` 4-bit | 2 | right shift of the sum (the "RCRAW CALC SHIFT" log) |
| `+0x20` | `0x480` = 1152 | = 9 x 512 / 4, the 14-bit black level after the 3 x 3 sum and the shift |
| `+0x24` | `0x8CC` = 2252 | not identified |
| `+0x10`, `+0x14`, `+0x18`, `+0x1C` | 32, 32, 307, 307 | not identified |
| `+0x2C`, `+0x30` | 2111, 1585, 1584 | input end coordinates |

So each W0 sample is the sum of 3 x 3 same-color sensor values shifted right by 2. It is taken before black subtraction and WB: the black level is 1152, and 9 x 16383 / 4 = 36861 when all nine are at full scale. This fits in 16 bits [I, consistent with all values]. With a CFA period of 2 the output keeps one color per sample, which is a binned Bayer mosaic [I]. A sample reaches full scale only when its nine pixels clip, so small clipped areas show as a raised mean, not as clipping [I]. Still open [O]: the output CFA order, the role of the unidentified words, and which buffer is complete when.

## 2. Where white balance is applied

The RTTI names of the CamCore register setters give the block order of the main pipeline [S]:

| Block | Setters (`N6Camera7CamCore...SetterE`) |
| --- | --- |
| Head (Bayer domain) | `HeadOpb` (optical black), `HeadPga`, `HeadShd` (shading), `HeadWb`, `HeadDcl`, `HeadMxc`, `HeadCho`, `HeadFk`, `HeadSnr`, `HeadZdl`, `HeadZ1c` |
| Sig | `SigItpBayer`, `SigItpAr`, `SigStlItp` (interpolation, that is demosaic), `SigWb`, `SigSgcUser` |
| Nr | `NrClp`, `NrNr`, `NrPln`, `NrWb`, `NrSgcUser` and Still/Movie variants |
| Arc, Rdc | `ArcDcl`, `ArcWb`, `ArcRc`, `RdcWb` |
| Dev | `DevAc`, `DevEdge`, `DevGam`, `DevLm`, `DevLut`, `DevPfr`, `DevYap`, `DevYc`, `DevYcp`, `DevYdet`, `DevVatr`, `DevAwc` |
| Dcv | `DcvCore` |

White balance is applied in Head, on the Bayer data before demosaic. Later blocks take WB-dependent settings (`SigWb`, `NrWb`, `ArcWb`) [I from names]. The debug-variable table names the CC module's gains `CC_WhiteBalanceGain_R/G/B` (`0x644E4368`/`6A`/`6C`, halfwords, next to `EC_DigitalGainCont`). They read zero in QEMU, so they are not a live mirror there [C]. `DCV::job_YC_CalcParam` only takes the WB gains as an input to lens correction, together with focus, zoom and iris (`0x639A01C0..`) [S].

## 3. YDET

**Register map** [S]. The YDET register snapshot routine (`0x63BF15BC`) reads `0xF3015800..+0x54` in the order of the debug-variable table `CUS_YDET_PASS_*` (`0x64663268..`, override bytes `0x645AF9BB..CC`, published by `0x63C39C36` in `PQD_YDET.cpp`):

| Offset | Control |
| --- | --- |
| `+0x00` | ON |
| `+0x08` | CLR |
| `+0x10` | INSEL |
| `+0x14` | RGB |
| `+0x18` | XSD_HD |
| `+0x1C` | LOG_ON |
| `+0x20` | OFFSET (16 bits) |
| `+0x24` | GAIN |
| `+0x28` | LPF_ON |
| `+0x30` | SKIP_MODE |
| `+0x38` | MODE |
| `+0x3C` | FLD |
| `+0x48..+0x54` | window (x, w, y, h) |

**Stock live values** (run `gf5`) [C]: ON 1, INSEL 3, RGB 0, LOG_ON 0, OFFSET 0, GAIN 8, LPF 1, SKIP 5, MODE 2. The window is x 14, w 1344, y 2, h 1242.

YDET sits in Dev, after Head WB and demosaic [S]. It feeds AE: the a6400 AE waits for its statistics, C08. With a channel selected by RGB and a log scale it could give a 40-bin per-channel histogram at no CPU cost, but only by taking it away from AE for those frames. The meaning of the INSEL and RGB values is open [O].

## 4. Measured histogram kernel

A hand-encoded A32 loop builds R, G and B 256-bin histograms from an RGGB 16-bit mosaic. Per quad it does two word loads, four `ubfx` (value >> 6), and four load-add-store bin updates.
- The disassembly was checked with Capstone.
- Unicorn ran it on a synthetic 352 x 240 frame with a clipped patch [C]. All 768 bins match a Python reference, including 293 R samples in the top bin.
- It executes **422,400 instructions for 84,480 pixels: 5.00 instructions per pixel**.

On the in-order Cortex-A5 (about 520 MHz, no NEON), take 1.5 to 3 cycles per instruction for load-use and read-modify-write stalls on bins in L1. That gives 7.5 to 15 cycles per pixel and **1.2 to 2.4 ms per 352 x 240 frame** on one core [I]: 1.2 to 2.4 % of a core at 10 Hz, 3.7 to 7.3 % at 30 Hz, with no subsampling. The figures sit inside E2000001's 5 to 19 cycles per pixel and are not measured on the camera. A per-quad clip bitmap (176 x 120 bits, 2.6 KiB) adds one compare per channel.

## 5. Feasibility

| Route | What it gives | Cost | Blocking unknowns | Rating |
| --- | --- | --- | --- | --- |
| **H2a: statistics from the RCRAW W0 frame** in an av-cam hook, published to `im.elf` through an LCC1-style shared block and drawn by the HUD kit | per-channel 256-bin histograms, clip counts and a coarse clip map (176 x 120 quads) in the raw domain, independent of picture style, WB, DRO and a B&W preview | about 1.2–2.4 % of one core at 10 Hz (section 4), 3 x 1 KiB of bins | output CFA order; buffer timing and a hook point after W0 completes; whether it runs the same way on hardware; small clipped areas are averaged (3 x 3) | **most promising** |
| H2b: reprogram SDEV (unity WB, gamma off, identity matrix; Cb/Cr rows at 32 to fit the offset range) | a 640 x 426 linear RGB-in-YC frame | same CPU cost as H2a | breaks Astra face, eye and subject detection while on; hardware acceptance untested | fallback |
| H2c: YDET per-channel | 40-bin hardware histogram, no CPU | none | steals frames from AE; INSEL/RGB meaning unknown | research only |
| **H1: known display transform** (unity Head WB in live view only, identity matrix and LUT, log EC curve) | the camera's own histogram and zebra read as log sensor luminance after demosaic, NR and shading | none | needs a hook on the live CC/WB output (as LCC1 does) separate from capture; live view looks flat and green; zebra on Y only; B&W preview incompatible | partial: luminance only |

## 6. Next steps

**Desk work still possible.**
1. Identify the remaining RCRAW words (`32`, `307`, `0x8CC`) and the output CFA order.
2. Find the W0 completion callback (`AsyncFOPD CB W`, `LatchFrameFOPD_*`) as the hook point, and which buffer it hands over.
3. Run a Unicorn proof of an av-cam statistics hook against that callback.

**Camera probes** (each needs the owner's go-ahead, in addition to E2000001 P1–P4):
- AIF0 W0 at page `0xF3002000` and IDT word RAM at page `0xF3031000` during stills live view (both ALLOWED by `devmem_policy`).
- The frame content itself (eSRAM `0xFE413E80`) is FORBIDDEN through `/dev/mem`. It can only be sampled by code in av-cam, that is a test mod copying a few hundred bytes into a shared block. That is a mod run, to be asked for separately.

## Reproduction

- QEMU runs `gf4` (breakpoints on the RCRAW calculation, rcraw params, YDET report) and `gf5` (HMP `xp` of `0x044E4366`, `0x044E428C`, `0x045AF9BB`, `0xF30317B0`, `0xF3021540`, `0xF3015800`, `0xF3002400`, `0xF3002480`, `0xFE413E80`, `0xF3020280`). Plans, events, logs and serial are in `artifacts/qemu-work/rawstats-2026-12-25/runs/`, local.
- Kernel benchmark: `artifacts/qemu-work/rawstats-2026-12-25/scripts/histbench.py` (Unicorn 2.1.4, Capstone; run with `python -I`).
