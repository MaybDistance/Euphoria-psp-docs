# On-disk formats

Every format this port reads or writes, at byte level. Three are Yu-RIS
formats recovered by inspection; four are formats this project invented.
All multi-byte fields are **little-endian**.

| Format | Direction | Owner | Reader / writer |
| --- | --- | --- | --- |
| `YPF` | original → us | Yu-RIS | `tools/ypf_extract.py`, `tools/assetlib.py` (`Ypf`) |
| `YSCM` / `YSTB` / `YSLB` / `YSCF` | original → us | Yu-RIS | `tools/yuris.py` |
| `PAK1` | us → PSP | this port | `tools/assetlib.py` (`PakWriter`), `psp/src/pak.c` |
| `FNT1` | us → PSP | this port | `tools/font_bake.py`, `psp/src/font.c` |
| `EVN1` | us → PSP | this port | `tools/evn_build.py`, `psp/src/story.c`, `tools/evn_vm.py` |
| `story.json` | us (PC only) | this port | `tools/evn_build.py`, read by the two packers |
| `save.dat` | PSP ↔ PSP | this port | `psp/src/main.c` |

Nothing in this document is guesswork beyond what is marked **unverified**.
The Yu-RIS structures were confirmed against Euphoria's own files (script
version `0x1DA`); where a field's meaning is still unknown, it says so instead
of inventing a name.

---

## 1. YPF — Yu-RIS package archive

One archive per content type (`bn.ypf` scenarios, `cg.ypf` art, `vo.ypf` voice,
`sn.ypf` music, `se.ypf` effects). Deflate-compressed members, no encryption of
the payload itself.

### Header (0x20 bytes)

| Offset | Type | Field |
| --- | --- | --- |
| 0x00 | `char[4]` | `"YPF\0"` |
| 0x04 | `u32` | version (selects the name-length swap table) |
| 0x08 | `u32` | entry count |
| 0x0C | `u32` | directory size |
| 0x10 | 16 B | unused here |

Entries begin immediately after the header, at `0x20`.

### Entry

| Type | Field | Notes |
| --- | --- | --- |
| `u32` | name CRC | not checked by this port |
| `u8` | encrypted name length | `decrypt_len(table, enc ^ 0xFF)` gives the real length |
| `u8[len]` | name bytes | XORed with one repeating key byte |
| `u8` | file type | ignored |
| `u8` | packed flag | non-zero → zlib-deflate the member |
| `u32` | unpacked size | checked after decompression |
| `u32` | packed size | bytes on disk |
| `u32` | data offset | absolute |
| `u32` | adler32 | not checked |

Name de-obfuscation, in the order it happens:

1. Length: XOR the stored byte with `0xFF`, then map it through the swap table
   for the archive version (`swap_table()` in `tools/ypf_extract.py`).
2. Key: the last four raw name bytes are the extension (`.png`, `.ogg`,
   `.ybn`), so `key = raw[-4] ^ 0x2E` (`0x2E` is `.`).
3. Decode: XOR every name byte with that key, then lower-case.

Three swap tables exist (`SWAP00`, `SWAP10`, `SWAP04`) and `swap_table()` selects
by version: `< 0x100` → `SWAP00`, `0x12C..0x195` → `SWAP10`, everything else
(including `0x100..0x12B` and `>= 0x196`) → `SWAP00`. `SWAP04` is defined but
never returned; it was kept from GARbro's table and no Euphoria archive needed
it. Euphoria's archives resolve correctly with this; a different Yu-RIS title may
not.

`tools/assetlib.py` maps the whole archive read-only instead of reading it into
memory — `cg.ypf` is 1.85 GB.

---

## 2. YSTB — Yu-RIS scenario bytecode

One `.ybn` per script. This is the format the whole conversion exists to
consume; the PSP never parses it.

### Header (0x20 bytes)

| Offset | Type | Field |
| --- | --- | --- |
| 0x00 | `char[4]` | `"YSTB"` |
| 0x04 | `u32` | version (Euphoria: `0x1DA`) |
| 0x08 | `u32` | instruction count |
| 0x0C | `u32` | instruction-block size, always `count * 4` |
| 0x10 | `u32` | attribute-descriptor block size |
| 0x14 | `u32` | attribute-value block size |
| 0x18 | `u32` | line-number block size |
| 0x1C | `u32` | reserved |

All four blocks are contiguous and in that order after the header:

```
0x20                    instructions   count * 4 bytes
+ instructions_size     descriptors    attr_desc_size bytes
+ attr_desc_size        values         attr_value_size bytes
+ attr_value_size       line numbers   line_numbers_size bytes
                        == end of file
```

`parse_ystb()` rejects the file when either size relation does not hold, so a
truncated extraction fails at the converter instead of producing a plausible
wrong script.

### Instruction (4 bytes)

| Type | Field |
| --- | --- |
| `u8` | opcode |
| `u8` | attribute count (`nattrs`) |
| `u8` | flag — not interpreted by this port |
| `u8` | unused |

The opcode number indexes the `YSCM` command table, which is what gives it a
name (`es.sp.set.set`, `GO`, `ES.SEL.GO`, …).

### Attribute descriptor (12 bytes)

| Type | Field |
| --- | --- |
| `s16` | attribute id |
| `s16` | type — `1` int, `2` double, `3` string |
| `u32` | size in bytes |
| `u32` | offset relative to the value block |

Attributes are handed to instructions **in declaration order**: instruction *i*
takes the next `nattrs` descriptors. There is no per-instruction pointer back
into the table.

### Per-script XOR

The value at `descriptors + 8` (the `offset` field of the first descriptor) is
the XOR key. When non-zero, the bytes from `0x20` to the end of the line-number
block are XORed with that key repeated as a 4-byte little-endian word. The
descriptor table itself is included in that range, so the key must be read
before the toggle — it is not obscured because reading it is the first thing
that happens.

### Related files in `ysbin/`

| File | Magic | What it holds |
| --- | --- | --- |
| `ystNNNNN.ybn` | `YSTB` | one scenario script |
| `yst.ybn`, `yst_list.ybn` | `YSTB` | index tables, not scenarios; both fail `parse_ystb()` by design and are skipped |
| `ysc*.ybn` | `YSCM` | command table: opcode → name → argument names |
| `ysl*.ybn` | `YSLB` | label table |
| `yscfg*.ybn` | `YSCF` | project config |

`YSCM`: version at `0x04`, then command records of opcode, name and its
argument list. Parsed by `parse_yscm()`; only the opcode → name mapping matters
to the converter.

`YSLB`: version at `0x04`, count at `0x08`, records from **`0x40C`** (a 255-entry
range table occupies `0x10..0x40B`). Each record is `u8 name_len`, name bytes
(CP932), `u32 id`, `u32 instruction_offset`, `u32 script_index`. This is how
`GO <label>` is resolved across files.

`YSCF`: version at `0x04`, screen width/height at `0x10` (1024×768 for
Euphoria), caption length at `0x4C`, caption at `0x4E` (CP932).

---

## 3. PAK1 — asset pack read by the PSP

Two files, `img.pak` and `snd.pak`. Random access by exact name, no
decompression, no signature check beyond the magic.

### Header (20 bytes)

| Offset | Type | Field |
| --- | --- | --- |
| 0x00 | `char[4]` | `"PAK1"` |
| 0x04 | `u32` | version, `1` |
| 0x08 | `u32` | entry count |
| 0x0C | `u32` | index offset |
| 0x10 | `u32` | names offset |

### Layout

```
0x00        header
0x14        payload    (each entry's bytes, back to back)
index_off   count * 12-byte records
names_off   NUL-terminated UTF-8 names, then EOF
```

Index record:

| Type | Field |
| --- | --- |
| `u32` | name offset, relative to `names_off` |
| `u32` | data offset, **absolute** in the file |
| `u32` | data size |

`data_off` is absolute on purpose: `pak_read()` seeks straight to it, and the
index costs one `sceIoRead` at open instead of a seek per lookup.

### Runtime index

`pak_open()` builds an open-addressed hash table (FNV-1a, linear probing, sized
to at least `2 × count`), so lookups never scan. Names are matched with
`strcmp` — case-sensitive, so packers must write the exact spelling the script
carries.

### Names used

| Prefix | Contents |
| --- | --- |
| `bg/…` | full-frame backgrounds |
| `ev/…` | event CGs and tip art |
| `spr/…` | character sprites |
| `bgm/…` | looping music |
| `voice/…` | one-shot voice |
| `se/…` | one-shot effects |

Image payloads are baseline JPEG 4:4:4 at quality 88 for `bg/` and `ev/`, and
PNG for `spr/` because sprites keep an alpha channel. Audio payloads are raw
MPEG-1 Layer III frames with no container — `snd.pak` stores no frame index,
`sceMp3` is handed the clip and parses from the first frame.

---

## 4. FNT1 — baked glyph atlas

No font rasteriser exists on the runtime side: glyphs are rendered once on the
PC into an 8-bit coverage atlas and copied into the framebuffer with a tint.

### Header (40 bytes)

| Offset | Type | Field | Current value |
| --- | --- | --- | --- |
| 0x00 | `char[4]` | magic | `"FNT1"` |
| 0x04 | `u32` | version | 1 |
| 0x08 | `u32` | glyph count | 110 |
| 0x0C | `u32` | atlas width | 512 |
| 0x10 | `u32` | atlas height | 48 |
| 0x14 | `u32` | line height | 21 |
| 0x18 | `u32` | ascent | 15 |
| 0x1C | `u32` | descent | 4 |
| 0x20 | `u32` | glyph table offset | 40 |
| 0x24 | `u32` | atlas offset | 2,240 |

The runtime reads `glyph_count`, `atlas_w`, `atlas_h`, `line_height`, `ascent`,
then rejects the file unless both `glyph_off + 20 × count` and
`atlas_off + atlas_w × atlas_h` fall inside the file. `build/font.bin` is
26,816 B, which is exactly `40 + 20 × 110 + 512 × 48`.

`line_height` (21) is `ascent + descent + 2` as baked, and nothing draws with
it: the text layout advances by `TEXT_LINE_H` (19) so four body rows plus an
18 px speaker row fit the 96 px box. The header field is descriptive, not
authoritative. Changing it does not move a glyph.

### Glyph record (20 bytes)

| Type | Field |
| --- | --- |
| `u32` | codepoint |
| `u16` | x, y in the atlas |
| `u16` | w, h |
| `s16` | ox, oy — pen position to glyph top-left, relative to the line box |
| `u16` | advance |
| `u16` | reserved |

The atlas is `atlas_w * atlas_h` bytes of coverage, one byte per pixel; the
glyph table is sorted by codepoint and searched with a binary search in
`font_glyph_for()`. A codepoint with no record is first transliterated to the
ASCII it stands for (`／`→`/`, `■`→`*`, `δ`→`d`, `ψ`→`p`, `音`→`O`, `凛`→`R`,
`U+3000`→space, `U+FFFD`→`?`); if that finds nothing either, it draws `?`.
`-DEUPHORIA_TRACE` logs each distinct unmapped codepoint once as
`glyph miss U+XXXX`.

Coverage: ASCII `0x20`–`0x7E` plus 15 extras — `0xA0, 0xB0, 0xD7, 0x2013,
0x2014, 0x2018, 0x2019, 0x201C, 0x201D, 0x2022, 0x2026, 0x2192, 0x2665,
0x2666, 0x266A`. `tools/blob_charset.py` reports which unknown codepoints the
current story contains, which is how the 15 were chosen; the transliteration
table covers the rest of the 20 distinct codepoints actually present.

---

## 5. EVN1 — the portable story stream

Flat op list, byte offsets as jump targets, all strings in one blob. Produced by
`tools/evn_build.py`, interpreted by `psp/src/story.c` and `tools/evn_vm.py`
with the same dispatch.

### Header (32 bytes)

| Offset | Type | Field | Current value |
| --- | --- | --- | --- |
| 0x00 | `char[4]` | magic | `"EVN1"` |
| 0x04 | `u32` | version | `1` |
| 0x08 | `u32` | op count | 92,206 |
| 0x0C | `u32` | string count | 41,865 |
| 0x10 | `u32` | ops offset | `0x20` |
| 0x14 | `u32` | strings offset | `0x7418C` (475,532) |
| 0x18 | `u32` | blob offset | `0x9CFB0` (642,992) |
| 0x1C | `u32` | blob size | 2,275,509 |

The loader treats `ops_offset` as the start pc and `strings_offset` as the end
of code. `op_count` and `string_count` are advisory; `story.c` does not use
them, `stage_release.py` prints them. The version field is not checked either —
only the magic and the four bounds relations are, so a `version 2` file with the
same layout would load.

### Ops

A string operand is a byte offset into the blob. The blob is a run of
NUL-terminated UTF-8 strings, so `offset 0` is a valid empty string and the
runtime reads until the terminator.

| Op | Name | Operands | Runtime effect |
| --- | --- | --- | --- |
| `0x00` | END | — | ends the story; unused by the converter |
| `0x01` | TEXT | `u32 name, u32 body` | show a line |
| `0x02` | CLICK | — | wait for advance |
| `0x03` | BG | `u32 file` | `img.pak` name, replaces the backdrop |
| `0x04` | EV | `u32 file` | event CG over the backdrop |
| `0x05` | SPR | `u32 slot, u32 file` | place a sprite in a character slot; the converter writes the character key (`MIY`), not the script slot (`SP002`) |
| `0x06` | SPR_OFF | `u32 slot` | clear a slot, addressed by the same character key the converter wrote on SPR |
| `0x07` | VOICE | `u32 file` | one-shot voice |
| `0x08` | BGM | `u32 file` | looping track; empty string stops |
| `0x09` | SE | `u32 file` | one-shot effect |
| `0x0A` | CHOICE | `u8 n, n × (u32 text, u32 pc)` | menu; `pc` must be a valid code offset |
| `0x0B` | JUMP | `u32 pc` | follow internally, never surfaces |
| `0x0C` | WAIT | `u32 ms` | parsed, not honoured (known issue 10) |
| `0x0D` | ENDGAME | — | terminate cleanly |
| `0x0E` | LABEL | `u32 name` | no visual effect; kept for debug |

`story_seek()` rejects targets outside `[ops_offset, strings_offset)`. CHOICE
options whose target falls outside that range are skipped at read time, and a
choice with no surviving option falls through instead of opening an empty menu.

An unknown opcode stops the scene (`EVN_END`) rather than letting the
interpreter misread operands as text offsets. `JUMP` chains are bounded at
100,000 hops per step and a self-jump ends the scene, so a looped script cannot
hang the guest thread.

---

## 6. story.json — conversion report (PC only)

Written next to `story.evn`; not shipped to the PSP. Both asset packers read it
to know which names to encode.

```json
{
  "version": 1,
  "entry": "00_op_01",
  "op_count": 92206,
  "chapters": [{"pc": 32, "script": 1, "title": "…"}],
  "labels": {"00_op_01": 32},
  "assets": {"bg": ["bg/bg_0001a"], "ev": [], "spr": [], "voice": [], "bgm": [], "se": []},
  "missing": []
}
```

| Field | Meaning |
| --- | --- |
| `entry` | label the stream starts at |
| `chapters` | first pc of each source script, 453 entries, in reading order |
| `labels` | every emitted label → pc, 879 entries |
| `assets` | the six name namespaces the stream references |
| `missing` | image keys the archive did not contain at conversion time |

`missing` is a **report**, not a runtime fault: `verify_paks.py` checks the
serialised stream, and currently resolves all 21,012 references. The two strings
it lists (`'V\x03\x00$…'` under `bg` and `spr`) do not survive into `story.evn`.

---

## 7. save.dat — one text slot

Written to `ms0:/PSP/GAME/EUPHORIA/save.dat`. Line-based, space-separated
fields, one tab inside the `line` record.

```
EUSV1
pc <decimal op offset of the line on screen>
bg <img.pak name>
ev <img.pak name>
cast <key> <img.pak name>        (zero or more, one per active slot)
line <speaker>\t<full source line>
```

- `pc` is the op that produced the visible line, not the next one, so loading
  replays that line from page 0.
- `bg`/`ev` may be empty after the corresponding field; the loader skips them.
- `cast` is replayed in file order; the runtime recomputes sprite positions
  from the key, so no coordinates are stored.
- `line` exists so the restored page shows the same text without re-walking
  from an earlier pc. Speaker and body are `TAB`-separated because speaker
  names contain spaces.

Size in practice is 57 B for a line with no active cast; it grows with the
length of the names, not with the text. The loader reads at most 16,384 B and
caps a single line at 2,048 B.

Failure modes: a missing file or wrong magic returns "no save"; a truncated
file loses whichever records did not survive, and the loader does not detect
that — it applies what it has. Known issue 19 covers newlines inside a line
body.
