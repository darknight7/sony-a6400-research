# E2000004 — RAW statistics on the ILCE-7RM4A, phase 1: one pointer hook and a frame/buffer counter, tested in the emulated firmware

- **Date:** 2026-12-25
- **Target:** ILCE-7RM4A 1.13 `av-cam.bin` (SHA-256 `44e0c17b...`, mapped at `0x635C6000`). Static analysis, QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`, stock firmware, live view in P mode), Unicorn 2.1.4 and an ARM cross build. No camera access.
- **Labels:** [S] static. [C] observed in QEMU or Unicorn. [I] inference. [O] open.
- **Builds on:** E2000003 (FOPD cycle, hook points, statistics blob), E2000002 (RCRAW W0 buffers), E0894 (7RM4A free tail RAM), E0900–E0904 (7RM4A RAM-only install route on hardware), E0647 and E1965 (cacheability of `/dev/mem` mappings and of the av-cam window).

E2000003 tested its statistics hooks by overwriting 8 bytes of av-cam code. A risk review for a first test on the owner's camera rejected that install: a two-word code patch is not atomic, it depends on I-cache maintenance from Linux, and a thread can be inside the patched prologue at the moment of the write. No hardware-proven 7RM4A mod patches av-cam instructions. LCC1 and MovieNR change data words only (a vtable word, GOT slot `+0x4AD8`). This pass replaces the code patch with a single aligned pointer write. It also builds phase 1 of a staged camera test: a counter that reads one word per frame and computes nothing.

## 1. Choosing the pointer

The candidate must satisfy these conditions [S][C]:
- It is reached once per VD frame on the `store_opd` path.
- It is held in a fixed RAM word that av-cam reloads on every use.
- It has exactly one reader.
- The new value is a valid target before and after the write.

| Candidate | Where | Verdict |
| :--- | :--- | :--- |
| Absolute pointers to `S_KickFOPD_2`, `S_SetFOPD` (`0x63B6D0BC`), the NSX PBL setup or `store_opd` | none in the binary [S] | not possible: reached only by direct `BL` (`0x639447DE` → `0x63B6CB14`, `0x6396D58C` → `0x63B6D0BC`) |
| Kick callback object (fn `0x63D95941`, invoker `0x63D95940`, `blx` at `0x63D95948`) | `0x6090DF74`, on the FOPD task stack [C] | rejected: no static address; its GOT source `+0x3010` (`0x6467D52C`) is read only at construction (`0x63945530`) |
| Frame delegate object `0x643768D0` (invoker `0x63D4EE22`: fn `[obj+8]`, adj `[obj+0xC]`, this `[obj+0x10]`) | static [C] | rejected: a reused message slot; its fn changed from `0x63D4EE41` to `0x63D4EE47` during the run, so a write could swap another message's handler |
| **GOT slot `+0x5658`, VA `0x6467FB74`** | static, value `0x63D4EE41` in the file [S] | **chosen** |

The chosen slot points at the thunk at `0x63D4EE40`, which is `ldm r1, {r1, r2}; b.w 0x63827DA0`. That branch leads to `store_opd` [S].
- **Single reader:** the only reader is the poster `0x63826CD4`, through a literal load at `0x63826CF6`.
- **Reloaded per post:** the poster loads the slot on every post and stores it as the fn of the message delegate. A changed slot therefore takes effect from the next posted frame, and restoring it is just as clean [S][C].
- **Atomic swap:** one aligned 32-bit store replaces it. The old value (`0x63D4EE41`) and the new one (trampoline `| 1`, Thumb) are both valid targets.
- **No relocated instructions:** no instruction is moved or relocated.
- **No conflict:** MovieNR uses slot `+0x4AD8`, a different word.

One consequence: messages already queued may still carry the trampoline address after an uninstall. **The blob therefore stays in RAM until power-off.** `rs1_ctl uninstall` restores the slot but never clears the code page. A second install in the same boot is refused, because the CODE page is no longer free RAM. Re-testing needs a battery pull.

## 2. Which word names the frame being written

The frame task does not receive the W0 destination. In run `ph5`, 15 candidate words were sampled at each PBL setup entry and at the frame thunk [C]:
- At every PBL entry, `0x644ABDD4` equals the destination just programmed.
- At every PBL entry, `0x644A8828` equals the other buffer.
- Several other candidates change in the middle of a cycle.

Phase 1 reads `0x644ABDD4` once per frame and logs it, so the camera itself will show whether this word is stable between kicks.

## 3. Phase 1 design

| Part | Content |
| :--- | :--- |
| Trampoline (`0x64700000`, Thumb) | `push {r0-r3, ip, lr}`; call `rs1_on_frame(SHM)`; `pop`; `ldr.w pc, =0x63D4EE41`. 28 bytes of stack on the frame task. |
| `rs1_on_frame` | Counts every call. When the control line holds magic `RS1C`, ABI 1 and enable 1, it reads the W0 word, tags it `A` / `B` / `?`, and does three things on a change: counts it, records the frames-since-last-change in a 16-bin histogram, and appends `{frame, tag, value}` to a 64-entry ring. No loops, no division, no calls. |
| Blob | 216 bytes, no data or bss, SHA-256 `dfb053f7...`. |
| SHM (`0x64710000`, 0x300 bytes used) | Line 0x00 written by Linux (magic, ABI, enable); line 0x40 written by av-cam (counters); 0x80 interval histogram; 0xC0 ring position; 0x100 ring. |
| `rs1_ctl` (Linux, root) | Commands `check`, `install`, `status`, `disable` and `uninstall`. 8.6 KiB static ARM ELF, no libc (raw EABI syscalls, as the camera-proven `mlv2_card_read.elf`), SHA-256 `4a9bfb3d...`. |

**Checks made by `rs1_ctl` before writing anything.** All of these must pass; otherwise it refuses and exits with status 2.
- The ORIL header data words at `0x035C60B8` read `645b1a00 000c8b1c` (1.13).
- The fingerprints match: thunk (8 bytes), poster (16) and handler `0x63827DA0` (16).
- The GOT slot holds the stock thunk, or the rs1 trampoline. Any other value is a refusal.
- In the stock state, the CODE page plus 16 KiB guards and the SHM page plus guards contain only boot fill (0 or within 10 bits of `0xAAAAAAAA`).

**Access rules.** Every read and write is checked against a fixed allow-list. Each `mmap` covers one 4 KiB page and is unmapped after use, and every write is read back. The order is: CODE pages (with the ARM `cacheflush` syscall), then the SHM page, then a re-check of the GOT slot, then the single GOT word.

### 3.1 Cache coherence and a deliberate deviation from the `ro_page` rule

`rs1_ctl` opens `/dev/mem` **without** `O_SYNC`. The reasons:
- The av-cam window lies in memrsv type 9, which is cacheable kernel lowmem at VA = PA + `0x60000000` (E1965).
- On present lowmem, `/dev/mem` without `O_SYNC` gives a cacheable mapping. With `O_SYNC` it gives a non-cacheable alias (E0647).
- A non-cacheable alias of memory that av-cam uses through its cache is not coherent. Reads can be stale, and a dirty av-cam line can later overwrite a write. The cacheable mapping has the same attributes as av-cam's own, so it stays coherent through the SCU and the shared PL310 (E0655) [I].
- For the code page, the `cacheflush` syscall cleans the D-side to the point of unification and invalidates the I-side. av-cam has no CP15 maintenance of its own (E1965).

This deviates from the project's `/dev/mem` rule (`O_RDONLY | O_SYNC`, `ro_page.c`). That rule targets unknown regions, where a cacheable mapping of a device can fault. The deviation is confined to three allow-listed RAM targets:
- the av-cam window words in the read list;
- the free tail pages `0x04700000` and `0x04710000`;
- the GOT word.

`tools/devmem_policy.py` was run on the 24 pages `rs1_ctl` maps, for a SIGBUS-catching reader:
- `0x035C6000` is ALLOWED (read on a camera before, E1880).
- The other 23 are GO. They lie in the av-cam ORIL range (PA `0x035C6000..0x048C5FFF`), which needs a per-address owner go-ahead.
- The policy covers reads only. It does not cover writes, nor mappings without `O_SYNC`.

`rs1_ctl` installs SIGBUS and SIGSEGV handlers that print and exit (status 3). A fault before the GOT word is written leaves av-cam unchanged. **The owner must approve this deviation explicitly**, together with the list in section 5.

## 4. Tests

| Test | Result |
| :--- | :--- |
| Host build of `rs1_ctl` against a fake `/dev/mem` (sparse file, offset = PA, av-cam at `0x035C6000`, `0xAA` fill in the tail) | 18/18 pass [C]: `check` → READY; `install` changes only CODE, SHM and the GOT word, and the GOT word becomes `0x64700001`; `check` then reports ALREADY INSTALLED; a second install is refused with nothing written; `uninstall` restores `0x63D4EE41`, clears enable and leaves the blob; a second uninstall is refused. Refused with nothing written: wrong header, wrong thunk bytes, foreign GOT value, a used word in the CODE guard, a used word in the SHM page. |
| The ARM binary itself, run in Unicorn with emulated syscalls over the same fake file | Same output and exit codes [C]. It opens only `/dev/mem`, read-only except for `install` and `uninstall`, and leaves no mapping behind. It installs its SIGBUS and SIGSEGV handlers first. `check` after `uninstall` answers REFUSE (CODE page not free), as designed. |
| Trampoline in Unicorn (25 calls, alternating W0 word, one bad value) | Registers r0–r4, ip, lr and sp are preserved, and the exit is `0x63D4EE40` in Thumb state. Writes go only to the SHM and the stack. `bad` = 1. With enable = 0 it forwards and counts only the call [C]. |
| QEMU run `p1e`: the installer's writes applied through the gdb stub in the same order, GOT word last | See below [C]. |

Run `p1e` (stills live view, stock firmware):
- **Preconditions:** all held in the live guest. Header, thunk and poster matched, the GOT slot was stock, and CODE and SHM were zero (QEMU does not reproduce the `0xAA` fill).
- **60 s with no breakpoint:** 333 calls, 333 frames, 84 changes, 0 bad. The interval histogram has 83 entries in bin 4 and none elsewhere: the W0 word changes every 4 frames. The ring shows strict `AAAA BBBB` alternation.
- **Kick correlation:** a breakpoint on the PBL setup over 10 kicks shows the counter advances exactly 4 frames per kick. At each kick, the last counted frame saw the buffer the previous kick programmed, and the word turns to the new destination at the kick. This settles the question left open in section 2 for the emulator: `0x644ABDD4` stays stable between kicks.
- **Uninstall:** after the GOT slot was restored and enable cleared, the call counter stayed at 372 for 25 s. No queued message carried the trampoline once the slot was restored. The design still keeps the blob resident.
- **Live view:** the screenshots after install, during the correlation and after uninstall are pixel-identical to a stock run at the same point (`ph4`).

The emulator's cadence is 4 frames per FOPD cycle. That count is exact, with and without breakpoints. E2000003's figure of 5 is superseded, because it came from breakpoint counts limited by a hit cap: `store_opd` stopped at 40 hits at 57.5 s, against 8 kicks. The camera's cadence depends on the real VD timing and is still open [O].

## 5. Camera procedure for phase 1 (not run; each step needs the owner's go-ahead)

Preconditions:
- firmware 1.13;
- empty dedicated SD card;
- charged battery;
- stills mode, live view, no recording.

Route: the RAM-only USB install route proven on another person's 7RM4A 1.13 (E0900–E0904), which runs a program as root. Its service session is the only brick-adjacent step (E0898).

Steps:
1. `rs1_ctl check`: read-only. Stop unless it prints `VERDICT: READY TO INSTALL`.
2. `rs1_ctl install`.
3. `rs1_ctl status` a few times over 30–60 s while the camera is used normally. Expected: `frames` grows at the live-view frame rate, `bad` stays 0, and the interval histogram has one dominant bin.
4. `rs1_ctl uninstall`.
5. Battery pull.

Physical addresses touched:

| PA | Size | Access | Why |
| :--- | :--- | :--- | :--- |
| `0x035C60B8` | 8 | read | firmware identity (ORIL header) |
| `0x03D4EE40` | 8 | read | thunk fingerprint |
| `0x03826CF6` | 16 | read | poster fingerprint |
| `0x03827DA0` | 16 | read | handler fingerprint |
| `0x0467FB74` | 4 | read, write (install / uninstall) | the GOT slot |
| `0x044ABDD4` | 4 | read | W0 word (informational) |
| `0x046FC000`–`0x04704FFF` | 36 KiB | read; write `0x04700000`–`0x04700FFF` | CODE page and guards |
| `0x0470C000`–`0x04714FFF` | 36 KiB | read; write `0x04710000`–`0x04710FFF` | SHM page and guards |

What the desk tests cannot settle [O]:
- the real cache behaviour of the cacheable `/dev/mem` mapping on the camera's kernel;
- whether the free tail pages are really unused on the owner's body (never surveyed on a 7RM4A; the fill check is the guard);
- the frame task's stack headroom (28 bytes are needed);
- the camera's FOPD cadence.

## 6. Correction to E2000003

E2000003 read the gdb `tid` values as RTOS tasks ("tid 01 IDT driver task", "tid 04 frame task"). In QEMU's gdb stub, threads are CPU cores. `store_opd` runs on one task (one stack, `sp` `0x60941DC8` / `0x60933DC8`) that moves between CPUs. The cycle order in E2000003 still holds, but its cycle length of five frames does not: section 4 measures four. A correction note was added to E2000003, and claim C2000007 was reworded.

## 7. Receipts (local, not committed)

`artifacts/qemu-work/rawstats-2026-12-25/`:
- `proto/phase1/`: `rs1.h`, `rs1_avcam.c`, `rs1_tramp.S`, `rs1_sys.h`, `rs1_ctl.c`, `build.sh`.
- `scripts/`: `test_rs1_ctl.py`, `uc_rs1_ctl.py`, `uc_rs1.py`, `rs1_inject.py`, `probe_ptrs.py`, `probe_w0var.py`, `indirect_chain.py`.
- `runs/`: `ph1`–`ph5` and `p1e` logs, plans, events, gzipped serial logs and screenshots, plus `p1e-rs1_blob.bin` (the tested blob, our own code).
