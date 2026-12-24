# E3500010 — A new HUD element in QEMU: scene node plus the generated layout's class and instance tables

- **Date:** 2026-12-24
- **Target:** ILCE-7RM4A 1.13 in QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`), shooting screen.
  - `share/app/viewStlrec.uxc` SHA-256 `a62041d8f252b40d0a1576be3947e160b145942f1ad3db2bc3571ff4f306b9c2` (33,852 bytes).
  - `lib/viewUnified2.so` SHA-256 `d838dd8da94afcd2ebb7c547ce76652b1f1bf86e0d7eef744dd4d4de77a2ad4d`.
  - `lib/libObj.so` SHA-256 `a73444c617095d93c23c048b0f25fc0a1adce6a771480dbe0cdbb973c7984dc4`.
- **Method:** the changed files are written only into a qcow2 overlay over the packaged `emmc.img`. The overlay holds only the changed 1 KiB blocks of the ext2 `/usr` partition (`nflasha15`, image offset `0x2E000000`), and `e2fsck -fn` is clean. The run reuses it through `run.sh`'s `PERSIST_EMMC_OVERLAY`. `emmc.img` and the packaged inputs are not modified. With a reused but unmodified overlay, `Backup.bin` is byte-identical to the one in `setting.tar`, and DISP behaves as in a fresh run (control run `h5`).
- **Labels:** [C] observed. [I] inference.
- **Builds on:** E3500009 (names, parent link, DISP states), E3500004 (record sections 1–3), E0857 (container table).

## Observed

- [C] **Growing a scene record.** A node can be appended to `0x7e008027` (`ST_NORMAL_INFO_OFF_LR`, the "no display info" state). The edit appends the node bytes after the last node, adds one entry to the node offset table, and moves the Section-1 offsets of all nodes by +2. It also adds the size delta to header words `+0x20`, `+0x24` and `+0x28`, keeps the Section-3 alignment tail, and moves the mode-0 container table entries of every later record. The project decoders read the result. All other 23 records of `viewStlrec.uxc` stay byte-identical.

- [C] **A grown record alone crashes the rebuild.** Runs with a new node and no code change all stop the same way. At the first DISP press, `im.elf (Appframework)` takes a page translation fault at address 0. The fault is at `libObj.so` `+0x8b1610`, a `ldr r3, [r0]` with `r0 = 0`, followed by a virtual call through `+0xa0`. The enclosing function (`+0x8b1570`) walks a listener list and calls `+0xa0`, `+0xa8` or `+0xac` on `[entry + 4]`, depending on the event kind. One entry is null. The live tree, walked after the press, is still the partly torn-down all-info tree (847 objects, 17 `LayoutMaster`), so the new scene was never built.

  | Run | Change | Result |
  | --- | --- | --- |
  | `h3` | + `ACT_IconIris` node, new instance `0x50524953` | crash after DISP |
  | `h4` | + `PAS_ProtoSingleLineLabel` "PRISM TEST", new instance `0x50524954` | same crash |
  | `h6` | as `h4`, but the record is moved to the end of the file and only its own table entry changes | same crash |
  | `h7` | same-size edit: `LayoutMaster` `0xd10a3927` position y 0 → 100 | no crash; "P" and "NO CARD" disappear in that state |
  | `h5` | reused overlay, no change (control) | normal DISP cycle |
  | `h8` | as `h4` + `viewUnified2` slot 35 rewritten (next item) | same crash |
  | `h9` | as `h4` + `viewUnified2` slots 35 and 32 rewritten | **new element drawn**, full DISP cycle, no exception |

- [C] **The generated layout class knows its scene.** The vtable of `LG_viewstlrec::LayoutST_NORMAL_INFO_OFF_LR` is at `0x9f70e0`. Two of its slots hold compiled copies of the scene content.
  - **Slot 35** (`0x1dfc60..0x1e013c`, 1,244 bytes) overrides `ux::wgtlay::LayoutConverter::getLayoutMasterWidgetID(unsigned, unsigned&)`. It is a binary compare tree that maps each instance hash to the instance of its `LayoutMaster` (or the root `0x984516c0`). It returns 0 on a hit and 8 on a miss. Run under Unicorn over all its literals and their ±1/±2 neighbours, it answers for exactly 100 hashes: the 100 instances of the expanded `0x7e008027` tree. One of them, `0x292c9e14`, is compared as `literal − 1`. All 36 root entries are nodes of the scene, so there is no unused slot.
  - **Slot 32** (`0x1e2228`) is a compare tree on the class hash. It accepts exactly the 23 classes used in the scene. `0x169a28b3` (`LayoutMaster`) takes its own branch. Any other class calls `ux::core::Log::write(0x40000000, ...)` and returns 0. The same check applies to the hit path, with arguments not decoded here.
  - The other slots return constants (group ID, layout ID, scene `0x02008027`) or are inherited `LayoutConverter` getters.
- [C] **The new element.** Run `h9` uses three changes:
  - the scene with the appended `PAS_ProtoSingleLineLabel` node: class `0x2ba9f9bb`, instance `0x50524954`, parent 0, text property `0xc83001e1` = `"PRISM TEST"`, quad `0x4c44c709` = 40×4, position (230,210), size 180×60, visible 1;
  - slot 35 rewritten in place as a table search. It holds the 100 original pairs plus `0x50524954 → 0x984516c0`, and gives the original's answer on 125 probes;
  - slot 32's compare tree rewritten in place as a list search. It holds the 23 original classes plus `0x2ba9f9bb`; the original prologue, logging tail and literal pool are kept. It gives the original's result on 224 probes (classes × flag × the two extra arguments).

  Patched files: `viewStlrec.uxc` SHA-256 `b3be5af8091c82ca350999cef728b86496ab6e1a120f9ce77bc64debb71bb53c` (33,940 bytes), `viewUnified2.so` `c6e7afff5222c8d56b1527042ab3b854e02dcbd533077f4d46ecb89c343b3283` (same size, bytes changed only in `0x1dfc60..0x1e22bf`).

  After DISP, the "no display info" screen shows **PRISM TEST** at (230,210). The walker finds a live `PAS_ProtoSingleLineLabel` on layer 2 with `pos = (230,210)`, `size = (180,60)`, `vis = 1`. The DISP cycle continues through the other four states without the label. On the second "no display info" state the label is built again, and it is still there 10 s later. No exception occurs in the run.

- [C] **Most `ACT_*` widgets exist in every DISP state.** Between the all-info and no-info trees of E3500009 (`w0`, `w1`), the only layer-3 `ACT_*` class missing from no-info is `ACT_WaterDepth`. Adding a second instance of a class that is already live (`ACT_IconIris`) is therefore a duplicate in that state.

## Answer

> **Update (E3500012):** only the slot-32 class check turned out to be required. The slot-35 table is never asked about the new instance, and the element works without changing it.

[I] An element is **new** when it has a new scene node. Such a node is accepted only if the generated layout class of its scene also knows it, in two places:
- its class, through the slot-32 class check;
- its instance, through the slot-35 instance-to-`LayoutMaster` table.

Both are compiled into `viewUnified2.so`, one pair per layout. So adding an element needs the scene node plus a change to that layout's two functions. On a camera, the code side would be a hook on those two virtual methods (for example a vtable slot swap from a loader payload) rather than a patched file. This record changes them only in a QEMU overlay. Changing an existing node in place (same size, h7) needs no code change.

The label class chosen here, `PAS_ProtoSingleLineLabel`, takes its text literally from the scene. That makes it a self-contained test element. It has no controller, so it shows a fixed string and does not update.

## Not answered here

- The arguments of slot 32 beyond the class hash (flag, `r3`, two stack words), and the text of its log messages.
- Whether other scenes or other generated slots also need the instance. Only `ST_NORMAL_INFO_OFF_LR` was changed, and only slots 32 and 35 reference scene hashes there.
- Why the rejected node leaves a null listener behind instead of an error path.
- Font, colour and alignment control of `PAS_ProtoSingleLineLabel`. Adding a controller-driven (`ACT_*`) element. The same change on a camera.

## Receipts

Untracked, under `artifacts/qemu-work/hud-2026-12-24/add-element/`:
- `runs/`: screenshots, event logs and gzipped serial logs of `h3`–`h9`;
- `plans/`: the run plans;
- `scratch/`: the scripts that build the record (`addnode.py`), the overlays (`mkoverlay*.sh`), the slot-35 and slot-32 rewrites with their Unicorn checks (`patch35.py`, `patch32.py`, `slot35.py`, `fnextent.py`), the node hex files, the extracted slot-35 table and the montages;
- `sha256.txt`.

The patched binaries and overlays are not kept in the repository.
