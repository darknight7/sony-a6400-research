# E3500011 — Scene record load path in libObj, and a new HUD element added at runtime with stock flash

- **Date:** 2026-12-24
- **Target:** ILCE-7RM4A 1.13 in QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`), shooting screen. Same input files as E3500010:
  - `lib/libObj.so` SHA-256 `a73444c617095d93c23c048b0f25fc0a1adce6a771480dbe0cdbb973c7984dc4`;
  - `lib/viewUnified2.so` SHA-256 `d838dd8da94afcd2ebb7c547ce76652b1f1bf86e0d7eef744dd4d4de77a2ad4d`;
  - `share/app/viewStlrec.uxc` SHA-256 `a62041d8f252b40d0a1576be3947e160b145942f1ad3db2bc3571ff4f306b9c2`.
- **Method:**
  - Runs `sc1`–`sc4` boot the packaged `emmc.img` with no overlay. No file on `/usr` is changed.
  - Guest shell commands go through the serial console.
  - The QEMU gdbstub is started at runtime from HMP (`gdbserver tcp::<port>`). `gdb-multiarch` sets breakpoints on `im.elf` virtual addresses. Each breakpoint logs registers and continues, so the guest is halted only while a breakpoint is handled.
  - Run `sc4` also changes process state through gdb, as described below.
  - All offsets are `libObj.so` file offsets, which equal the offsets from its load base.
- **Labels:** [C] observed. [I] inference.
- **Builds on:** E3500010 (grown record `0x7e008027`, slot 32/35 rewrites), E0857 and E0513 (container table), E3500009 (DISP states).

## Observed: how a scene record is loaded

- [C] **Scene files are mapped, not read.**
  - `/proc/<im.elf>/maps` lists each opened `.uxc` once, as a read-only private file mapping (`r--p`). For example, `viewStlrec.uxc` is mapped over `0x9000` bytes for a `0x843c`-byte file. Its descriptor stays open (`/proc/<im.elf>/fd`).
  - The file is opened by `+0x86d1a4`. It calls `open(path, O_RDONLY)` with a path relative to the working directory (`./viewSettingMenu.uxc`, `./LayoutMaster_Menu.uxc`, `./master_camera.uxc`), then `fstat` (`+0xe272d4`).
  - It then maps the file through `+0x878fb8` with `PROT_READ` and the file size, and stores the size and the base at `+0x20` and `+0x24` of its object. This is static reading of `+0x86d1a4`; the `open` calls were observed.
- [C] **`getRecord` at `+0x860810`.**
  - Arguments: `(db, resource_id, &handle)`.
  - It splits the resource ID into a file index (high bits) and a record index (low 13 or 9 bits, chosen by a database flag at `+0x85fd4e`).
  - It gets the container through `+0x860708`, then the record from the mode-0/1/3 slot lookup at `+0x85fc5c`. That lookup is the ILCE-7RM4A copy of the ILCE-6400 `0x0079d5a4`; the header getters are at `+0x85fb6c..+0x85fbc8` and the magic checks use literals at `+0x860348` and `+0x8603a0`.
  - On success it stores the container handle through the third argument and returns the record pointer. The pointer points into the file mapping: for `0x02008027` it was the mapping base `+0x17e4`, which is the offline slot offset.
- [C] **Every DISP press re-reads the scene record.**
  - Each press calls `LayoutGroupManager::openLayout` at `+0x5f9d68` (string "LayoutConveter and uxc is not match") for group `cd53a632`. It is followed by exactly one slot lookup in `viewStlrec.uxc`.
  - The five DISP states read indices 38, 39, 42, 41 and 81 (resource IDs `0x02008026`, `0x02008027`, `0x0200802a`, `0x02008029`, `0x02008051`), then the cycle repeats.
  - Leaving the menu rebuilds the shooting screen the same way and reopens `master_camera.uxc`. `viewStlrec.uxc` stays mapped from boot and is not reopened.
- [C] **The scene request runs through the resource manager.** The `getRecord` call comes from `+0x86b89e`.
- [I] **The full call chain is not confirmed.** A scan of the stack for return addresses at the lookup reads, from the lookup outwards:
  - `+0x86b89e`, `+0x8626a0`, `+0x8793ce`, `+0x86272a`;
  - `+0x61e502`, inside a non-exported helper at `+0x61e4f4` next to `ResourceManager::request`;
  - `+0x5f653e`, then `LayoutGroupManager` frames down to `openLayout`.

  The scan can include stale words, so this chain is an inference.

## Observed: the element of E3500010 with no file changed (run `sc4`)

- **Record buffer.**
  - A probe library, `recbuf.so` (SHA-256 `a91ceeafbb2ab4b4a863ff02c789df1d1d5493f9ed96f482560182e767474e3a`, untracked: it embeds firmware-derived bytes), is loaded into `im.elf` with `dlopen` by the ptrace helper of E3500009. It is never unloaded.
  - Its writable data page holds a copy of the grown record `0x7e008027` from E3500010 (2,704 bytes) at `0x121ef020`.
  - That address is outside every `.uxc` mapping (`viewStlrec.uxc` was at `0x0ff55000..0x0ff5e000`).
- **Code side.** gdb writes the E3500010 rewrites of slots 35 and 32 into the mapped `viewUnified2.so` text: 1,244 bytes at `+0x1dfc60` and 148 bytes at `+0x1e222c`. It checks the original bytes before writing and reads the result back.
- **Data side.**
  - A breakpoint at `getRecord` entry keeps `r1`. A breakpoint at `+0x860890` (`mov r0, r4` before the return) replaces `r4` with the buffer address when `r1 == 0x02008027` and a flag file exists on the host.
  - The container handle is left as returned.

| Step | `getRecord(0x02008027)` result | No-display-info screen | Widget tree | Exception |
| --- | --- | --- | --- | --- |
| slots patched, flag off | `0x0ff567e4` (file mapping) | stock | — | none |
| flag on, one full DISP cycle | `0x0ff567e4` → `0x121ef020` | **PRISM TEST** at (230,210) | 1 live `PAS_ProtoSingleLineLabel`, pos (230,210), size 180×60, vis 1 | none |
| flag off, one full DISP cycle | `0x0ff567e4` | stock | 0 `PAS_ProtoSingleLineLabel` | none |
| slots restored, flag on (negative control) | `0x0ff567e4` → `0x121ef020` | — | — | `im.elf (Appframework)` page translation fault at 0, PC `libObj +0x8b1610` |

The negative control fails the same way as the overlay runs h4 and h8 of E3500010.

## Answer

[C] A scene record does not have to come from its file. A record placed in ordinary process memory and returned by `getRecord` for its resource ID is parsed and built. It shows the same element as the patched file of E3500010, and it is rebuilt on every DISP. The flash is stock.

[C] The generated-layout slots are still required. The substituted record alone faults at the next rebuild, as in E3500010.

[I] This gives a mod design that needs no file on internal flash:
- a hook on `getRecord` (`+0x860810`, or its caller `+0x86b89e`) that returns a mod-owned record for chosen resource IDs;
- a replacement of the two vtable slots of the layout class (vtable `0x9f70e0` in `viewUnified2.so`).

The Mod Loader v2 core applies relocated hook records and owns RWX memory inside `im.elf`, which is what both parts need. The change would take effect at the next DISP or menu exit, because both rebuild the screen. Path redirection at `+0x86d1a4` would only reach files opened after the hook, and `viewStlrec.uxc` is opened at boot.

## Not answered here

- A hook built as an SMOD v2 mod, and any run on a camera.
- Whether every caller holds the record pointer only during the build. In these runs the buffer is never freed.
- Whether a resource ID can be served by more than one path. Only the `getRecord` reads were seen for the scene, but other resource types were not checked.
- `getRecord` runs for every resource type, hundreds of times per screen. Its cost with a filter installed was not measured.
- Other bodies and firmware versions. The offsets are those of ILCE-7RM4A 1.13.

## Receipts

Untracked, under `artifacts/qemu-work/hud-2026-12-24/scene-load/`:
- `runs/`: screenshots, event logs and gzipped serial logs of `sc1`–`sc4`;
- `scratch/`:
  - the gdb scripts: `gtrace.py` (log-only trace) with its log `gtrace.log`, and `gredir.py` (patch and substitution) with its log `gredir.log`;
  - the run plans and command files;
  - the scanners `tdis.py`, `strxref.py` and `blcallers.py`;
  - `rec.py` (container slot reader), `recbuf.c` and `vu2patch.json` (the slot byte runs);
- `sha256.txt`.
