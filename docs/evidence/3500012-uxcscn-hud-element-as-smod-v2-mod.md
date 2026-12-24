# E3500012 — The E3500010 HUD element as a Mod Loader v2 (SMOD v2) mod, in QEMU

- **Date:** 2026-12-24
- **Target:** ILCE-7RM4A 1.13 in QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`), shooting screen, packaged `emmc.img` with no overlay. Same input files as E3500010 and E3500011:
  - `lib/libObj.so` SHA-256 `a73444c617095d93c23c048b0f25fc0a1adce6a771480dbe0cdbb973c7984dc4`;
  - `lib/viewUnified2.so` SHA-256 `d838dd8da94afcd2ebb7c547ce76652b1f1bf86e0d7eef744dd4d4de77a2ad4d`;
  - `share/app/viewStlrec.uxc` SHA-256 `a62041d8f252b40d0a1576be3947e160b145942f1ad3db2bc3571ff4f306b9c2`.
- **Method:**
  - Mod Loader v2 is installed from the serial console as in E0828: `mlv2_guard install`, core and mods in `/tmp_bt`.
  - The mod is switched in `MENU → Mods`. No gdb and no probe library take part in the change itself.
  - The in-guest walker of E3500009 (`hudwalk.so`, loaded with `hudprobe`) only reads the widget tree after a change.
- **Labels:** [C] observed. [I] inference.
- **Builds on:** E3500010 (scene node, slots 32/35), E3500011 (`getRecord`, per-DISP re-read), E0828 (Mod Loader v2 on this body), `tools/native_camera/mlv2/mlv2.h` (SMOD v2 format, RLC1).

## The mod

`HUD Test Label`, an SMOD v2 file of 1,896 bytes. It has three hooks, an `on`/`off` pair, a 3,072-byte bss, and an RLC1 table over `libObj.so` and `viewUnified2.so` (reference layout `tools/native_camera/mlv2/reference_layout_ilce7rm4a.txt`).

Each hook replaces the first 12 bytes of a function with an absolute jump into the mod, using the packer's template; the loader checks the original bytes first. A trampoline in the mod replays the 12 bytes and continues in the stock function. All three prologues can be replayed outside their function:
- `getRecord` has no PC-relative instruction there;
- in slots 32 and 35, the only PC-relative load is a hash constant, which the trampoline loads from its own literal;
- slot 35 also has a `beq.w`, which the trampoline turns into two absolute jumps that keep the flags of the `cmp`.

| Hook | Target | Change |
| --- | --- | --- |
| `getRecord` | `libObj.so +0x860810` | Calls the stock function. For resource `0x02008027` it hashes the returned stock record (2,616 bytes, FNV-1a `0x542a7ec4`). On a match it returns a grown copy kept in the mod's bss; on a mismatch it returns the stock pointer and logs a refusal. |
| slot 32 | `viewUnified2.so +0x1e2228` | For class `0x2ba9f9bb` it returns what the stock function returns for a known non-`LayoutMaster` class: 1 when the flag is 1 and the third and fourth arguments are 0, otherwise 0. Every other class goes to the stock function. |
| slot 35 | `viewUnified2.so +0x1dfc60` | For instance `0x50524954` it writes `0x984516c0` and returns 0. Every other instance goes to the stock function. |

The grown record is built once, on the first `getRecord` hit after ON, from the mapped stock record plus the 82-byte node of E3500010. This is the record-level part of E3500010's `addnode.py`, ported to C:
- node offset table +1 entry, existing offsets +2;
- header words `+0x20`/`+0x24`/`+0x28` + 84;
- alignment tail kept.

The mod therefore carries only its own node bytes, not a copy of the firmware record. A compare-and-swap on a state word makes concurrent first calls safe: only one thread builds, the others return the stock record until the build is done.

## Checks before QEMU

- [C] **Record builder on the host.** On the stock `viewStlrec.uxc` record at file offset `0x17e4`, it gives 2,704 bytes, byte-identical to the E3500010 grown record. It refuses a too-small buffer and a record with a corrupted node count.
- [C] **Slots under Unicorn.**
  - Setup: `viewUnified2.so` mapped at its reference base; the mod loaded and its two `viewUnified2` hooks written as the core writes them.
  - Slot 35, 746 probes (every literal of the function ±2): the hooked results equal the stock results, including the stock 100 hits. The new instance returns 0 with `0x984516c0`; the stock function returns 8 for it.
  - Slot 32, 1,016 probes (literals ±2 × flag × two extra arguments): the hooked results equal the stock results, including the stock 23 classes. The new class is accepted only for flag 1 with both extra arguments 0; the stock function rejects it.
- [C] **Packer report.** Exactly four relocated words: the three resume addresses and the slot-35 equal-branch address. Neither hash constant falls in a library range.

## Observed in QEMU

| Run | Mod build | Steps | Result |
| --- | --- | --- | --- |
| `ht1` | all three hooks | DISP to no-info (stock); ON in Mods; menu exit; five DISP presses; OFF; menu exit; five DISP presses | label after ON and on the next no-info state, gone after OFF |
| `ht2` | no slot-35 hook | ON; menu exit; OFF; menu exit; ON again; menu exit | label, gone, label again |
| `ht3` | no slot-32 hook | ON; menu exit; five DISP presses | no label; the menu stays on screen under the HUD in every state |

- [C] **`ht1`, ON.**
  - Before ON, the no-display-info state is stock.
  - After ON and the menu exit, **PRISM TEST** is drawn at (230,210).
  - The walker finds a live `PAS_ProtoSingleLineLabel` on layer 2 with `pos = (230,210)`, `size = (180,60)`, `vis = 1` (1,425 objects).
  - In the DISP cycle it shows only in the no-display-info state and is built again when the cycle returns there.
  - The mod log reports the grown record (`0xa90` = 2,704 bytes). The core log shows `core_view_bias ff138000` (QEMU base − reference base) and `mod_on`.
- [C] **`ht1`, OFF.**
  - After OFF and the menu exit, the label is gone, and the walker finds no `PAS_ProtoSingleLineLabel` (1,422 objects).
  - The counters logged at OFF: 2 calls for the scene, 2 substitutions, 0 refusals, 2 slot-32 calls for the new class, **0 slot-35 calls for the new instance**.
  - No exception occurred in the run.
- [C] **Control for the missing "P".** Right after a menu exit, the no-display-info state lacks the mode icon "P" with the mod ON and also with it OFF. It returns after a DISP cycle, so this is stock behaviour, not an effect of the mod.
- [C] **`ht2`: slot 35 is not needed for this element.** The mod without the slot-35 hook draws the same live label (walker: pos, size and `vis` as in `ht1`). It removes it on OFF (0 labels) and draws it again on a second ON. At the second ON the core reloads the mod: bss zeroed, record rebuilt, 2,704 bytes. No exception occurred.
- [C] **`ht3`: slot 32 is needed.**
  - Without the slot-32 hook, the menu exit after ON does not build the no-display-info layout.
  - The Mods menu stays drawn under the shooting-screen elements in all five DISP states, and the walker counts 319 objects.
  - No exception monitor entry appears in the 100 s between the exit and the end of the run. This differs from the fault at `libObj.so +0x8b1610` that E3500010 (`h4`, `h8`) and E3500011 saw when the first rebuild came from a DISP press.

## Answer

[C] The test element of E3500010 can be added with stock flash by an ordinary SMOD v2 mod: three entry hooks, switched ON and OFF from the Mods menu. It takes effect at the next DISP change or menu exit. [C] Of the two generated layout functions, only the slot-32 class check needs the new class. The slot-35 instance table was never called for the new instance (`ht1`, 0 calls), and the element works without that hook (`ht2`). This corrects the E3500010 answer, which named both slots; E3500010 never tested slot 32 alone.

[I] The default build keeps the slot-35 hook. Another path may ask for the new instance's `LayoutMaster`, and none was exercised here. The hook costs one compare for the other instances.

## Not answered here

> **Update (E3500013):** the cost of the `getRecord` hook is measured there, and the reload question is checked with watchpoints. The mod now keeps the grown record in a read-only file mapping instead of the bss.

- The mod on a camera. The hook targets and the reference layout are the 1.13 ones, and nothing here was run on hardware.
- The cost of the `getRecord` hook. It adds a call and a compare to every record read, and the call rate was not measured.
- What happens to the drawn layout when the core reloads the mod while it is OFF. The bss buffer is zeroed and rebuilt at the same address, but a layout built from it is torn down before that only if a DISP change or menu exit has happened since OFF.
- The other `ht3` failure mode: why a rejected class after a menu exit leaves the menu drawn, while after a DISP press it faults.
- Other scenes and other bodies.

## Receipts

Untracked, under `artifacts/qemu-work/hud-2026-12-24/`:
- `mod/`: the mod sources (`hud_test_label.c`, `hud_test_label_tramp.S`, `htl_record.h`), `build.sh` (`HTL_SKIP` selects the test builds), the host record check (`host_test.c`) and the Unicorn slot check (`uc_slots.py`);
- `smod/builds/`: the three `.mod` files with the packer reports, disassembly and symbols;
- `smod/runs/`: screenshots, event logs and gzipped serial logs of `ht1`–`ht3`;
- `smod/plans/`: the run plans;
- `smod/sha256.txt`.

Hashes:
- default mod: SHA-256 `7f82da2fb981bcff5865ae067cd07f37b220e666159a6abc6fe86a13efeb5d89`;
- no-slot-35 build: `f0950f737ae503a28ca83b262f52c8aa5853d0465e916009007453623eed0a8c`;
- no-slot-32 build: `6ef8b3e7f0fdccd368c168b0ea640b864027ba72fcdb9375e9d44170313bc57a`;
- core: `800710d98c13955820c26e38fe7c4408d8abf2e3570f715b703c63fd120fcb6a` (code FNV `68d19ee2`).

The mod source is not in this repository: mods belong to `prism-mods`.
