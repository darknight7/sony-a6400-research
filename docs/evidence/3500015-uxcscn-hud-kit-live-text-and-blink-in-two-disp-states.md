# E3500015 — HUD kit: live text and native blinking on new elements in two DISP states, found through the firmware's instance lookup

- **Date:** 2026-12-25
- **Target:** ILCE-7RM4A 1.13 in QEMU (`sony-a6400` machine, `RECIPE=ilce_7rm4a`, `-icount shift=0,sleep=on`), stock `/usr`, Mod Loader v2 installed from the console as in E3500012. Same input files as E3500010–E3500014 (`libObj.so` `a73444c6...`, `viewUnified2.so` `d838dd8d...`, `viewStlrec.uxc` `a62041d8...`).
- **Labels:** [C] observed. [I] inference.
- **Builds on:** E3500009 (DISP states, layouts, runtime objects), E3500010 (slots 32 and 35), E3500012–E3500014 (the SMOD v2 mod, its record file mapping).

E3500012–E3500014 add one fixed label. This record turns that into a small kit for SMOD v2 mods: the mod lists text elements with a position per DISP state and sets text, blinking and visibility at run time; the kit grows the scene records, finds the live widgets and applies the changes on the UI thread. The test mod shows three labels `R nnn`, `G nnn`, `B nnn` fed by a synthetic counter (no image data); a label blinks while its value is 240 or more.

## Kit

- **Hooks** (Mod Loader v2 entry hooks, 12 bytes each, with trampolines that replay the replaced instructions):

  | Hook | Address | Role |
  | --- | --- | --- |
  | `getRecord` | `libObj` `+0x860810` | for `0x02008027` and `0x02008026`, returns the stock record plus one `PAS_LabelCustom` node per element (E3500012; refused unless the stock record's length and FNV-1a match) |
  | slot 32, two layouts | `viewUnified2` `+0x1e2228`, `+0x1e2550` | accepts `PAS_LabelCustom` (`0x76f0b37a`) with the stock rule for known classes |
  | slot 35, two layouts | `viewUnified2` `+0x1dfc60`, `+0x1e06d4` | maps the kit's instances to the root `LayoutMaster` `0x984516c0`; every other instance goes to the stock code |
  | widget timers | `libObj` `+0x626ef8` | runs the kit tick (at most every 100 ms) on the UI thread before the firmware processes its widget timers |

- **Scene table.** One row per DISP state: resource ID, stock record length and FNV-1a, the two hashes the state's layout class returns from vtable slots 2 and 3, and the root `LayoutMaster`.

  | State | Resource | Stock record | Layout class (vtable) | Group, layout |
  | --- | --- | --- | --- | --- |
  | no display info | `0x02008027` | 2,616 bytes, `0x542a7ec4` | `LayoutST_NORMAL_INFO_OFF_LR` (`0x9f70e0`) | `0xcd53a632`, `0x421d6f27` |
  | all info | `0x02008026` | 2,532 bytes, `0x77cd640b` | `LayoutST_NORMAL_WITH_INFO_LR` (`0x9f72f0`) | `0xcd53a632`, `0xf84c57e5` |

  Record lengths run to the next record. `0x02008026` ends with 4 zero bytes after its last section, `0x02008027` with 2, so the record grower accepts up to 7 zero bytes there (host test: 8 are refused).
- **Widget calls** (all `libObj`): `GEN_Label::setTextDirect` `+0x1165ba`, `GEN_Label::startBlink(WGT_Period)` `+0x116d90` (called with 500), `GEN_Label::stopBlink` `+0x1163e4`, `ux::gfxeng::Element::setVisible` `+0x635890`, `WidgetSystem::getWidget(ID)` `+0x625b20`, `Widget::getFirstChild`/`getNextSibling` `+0x621984`/`+0x621954`. The text is drawn by the `GEN_Label` child of the `PAS_LabelCustom` (RTTI name `9GEN_Label`).
- **Checks before QEMU.**
  - Host test: both grown records are built (2,896 and 2,812 bytes) and every node of both decodes with `uxc_scene_decode.parse_typed_value`; the grower's refusals hold (bad node-table shape, too small output, non-zero or 8-byte padding).
  - Unicorn, `viewUnified2` mapped at the reference base, mod loaded as the core does: slot 35 of both layouts gives the stock answer on 750 and 780 probes (100 stock hits each, 0 differences) and `0x984516c0` for the three new instances; slot 32 of both layouts, 1,296 probes each, 0 differences, `PAS_LabelCustom` accepted only for the stock rule. The timer hook leaves registers and the live stack equal to the stock code at the resume point (8 seeds).
  - Build `hk6`: 7,048 bytes, 6 hooks, 17 relocated words; the scene table holds no relocated word. SHA-256 `97eef84ad4c9453325e5548d06e57a828358c653570e278d6e528e0036a23883`.

## Finding the widgets

- [C] **The instance hash is not a field of every widget.** Run `hk1` looked for `PAS_LabelCustom` widgets whose word at `+0x144` held an element's instance. It found none (`resolved 0`), while the three labels were drawn with the template text at the expected positions. The walker's raw dump of the three new widgets (`hk2`) shows two pointers and `0xb9` at `+0x144..+0x14c`, no instance. E3500009 saw the instance at `+0x144` on `LayoutMaster` objects only.
- [C] **The firmware's lookup by instance.** `LayoutConverter::getWidget(unsigned)` (`libObj` `+0x5fba58`) calls the layout object's vtable slots 2 and 3 and passes their results, with the instance, to the static `WidgetLayouter::getWidget(group, layout, instance, ErrorCode&)` (`+0x5fd38e`). That finds the group (error 2 if absent), the layout in it (error 3), then calls the layout's virtual `getWidget` (vtable `+0x38`), and returns a widget pointer or NULL. Slots 2 and 3 of the two generated classes return the constants in the table above.
- [C] **Slot 35 is consulted by that lookup.** Without a slot-35 hook (`hk3`), the call returns NULL with error 8 for the new instances in the no-info state, and error 3 in the other DISP states. 8 is slot 35's miss value (E3500010). With the hook (`hk4`), it returns the three `PAS_LabelCustom` widgets. E3500012 found slot 35 not called while the layout is built; it is called by this lookup. [I] So an element that only needs to be drawn does not need slot 35, but one that code wants to find by instance does.
- **Kit rule.** After each substituted `getRecord` the kit drops the IDs it holds and looks the elements up again in the layout of that scene: every tick for 3 s, then every 2 s, and not after 30 s. A widget returned by the lookup must have the RTTI name `15PAS_LabelCustom`, or it is not used. Only the widget's runtime ID (`+0x24`) is kept; each tick fetches the widget again through `WidgetSystem::getWidget`, which returns NULL once the widget is destroyed.

## Observed in QEMU

Runs `hk4` (no-info only, 4 hooks) and `hk6` (both states, 6 hooks) follow the plan of `hk1`: ON from MENU > Mods, menu exit, 24 s of updates, a full DISP cycle, OFF, a DISP cycle, ON again; `hk6` also visits all info (four DISP presses from no info) and returns to no info.

- [C] **Live text.** The three labels show `R`, `G` and `B` with values that change between screenshots 4 s apart (for example R 97, 115, 134, 153, 171 in `hk4`). The text is the firmware's label style: white with a dark outline, readable on the light and the mid-grey test bars without a background.
- [C] **Native blinking.** In `hk4`, frame `v2` lacks the `B` line while B was 247, and frame `u2` shows `R 253`: the label is shown and hidden by the firmware's own blink. The kit made 12 (`hk4`) and 15 (`hk6`) start or stop calls.
- [C] **Rebuilds.** Every build of a table state is followed by a new lookup that finds all three widgets with the new IDs.

  | `hk6` step | Scene | Widget IDs |
  | --- | --- | --- |
  | menu exit after ON | no info | `b7e`, `b80`, `b82` |
  | DISP cycle | all info, then no info | `165a`…`165e`, then `18d5`…`18d9` |
  | four DISP presses | all info | `23b0`…`23b4` |
  | menu exit after the second ON | no info | `39e4`…`39e8` |

  In all info the labels are at x = 100, right of the left icon column; in no info at x = 20. The histogram, level and viewfinder states are not in the table and are not changed; there the stale IDs return NULL and the retries end with error 3.
- [C] **Counters at OFF (`hk6`).** Substituted builds 3 (no info) and 2 (all info), 0 refused; 23 lookup rounds, 15 widgets resolved, 0 non-`PAS_LabelCustom` results; 762 text changes; slot-32 hits 9 and 6, slot-35 hits 9 and 6; the widget-timer hook ran 8,798 times in 48.4 s, 471 of them as kit ticks.
- [C] **OFF and ON.** After OFF and a DISP cycle the labels are gone; after ON they are back, and both record mappings are reused (`existing record mappings 1` per scene, one mapping of the no-info record file in `im.elf`). No exception or fault line appears in `dmesg` or in the serial logs of `hk1`–`hk4` and `hk6` (the only match is the kernel command line option `exception.reboot=1`).

## Answer

[C] In QEMU, an SMOD v2 mod can add text elements to two DISP states of the ILCE-7RM4A 1.13 shooting screen and drive them at run time: text and the firmware's own blinking change on live widgets, the elements are found again after every rebuild, and ON/OFF works as in E3500014. The kit finds its widgets with the firmware's `WidgetLayouter::getWidget`, which needs the slot-35 hook for new instances. The label style is readable on the test pattern without a background.

## Not answered here

- The camera. Nothing ran on hardware; that needs the owner's go.
- Readability over real scenes (the QEMU picture is a fixed grey test pattern).
- The unit of `WGT_Period` (the kit passes 500; the blink was seen, its period was not measured).
- Other DISP states, the EVF, movie mode and other bodies or firmware versions: each needs its row in the scene table (record hash, layout hashes, slot 32/35 sites).
- Two kit-based mods at once. The second would find the hook sites already changed; Mod Loader v2 compares the original bytes before it writes a hook.

## Receipts

Untracked, under `artifacts/qemu-work/hud-2026-12-24/`:
- `kit/`: the kit sources (`hudkit.c`, `hudkit.h`, `hudkit_7rm4a113.S`, `hk_record.h`, `hk_maps.h`), the demo `rgb_demo.c`, `build.sh`, `host_test_kit.c`, `uc_slots.py`, `uc_timers.py`;
- `kit-runs/`: builds `hk1`, `hk3`, `hk4`, `hk6` with `sha256.txt`, the plans, screenshots, event logs and gzipped serial logs of `hk1`–`hk4` and `hk6`, `checks.txt` (host test and Unicorn output), and the two grown records.
