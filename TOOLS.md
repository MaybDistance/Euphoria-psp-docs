# Tool reference

`tools/` is three different things wearing one directory:

1. **Pipeline** — required to produce a playable build, in order.
2. **Diagnostics** — read evidence back out of a build or a capture.
3. **Probes** — one-off experiments kept because they document how a format or
   a bug was pinned down. Nothing calls them; some will not run as-is.

Dependencies are deliberately thin: `build_assets.py`, `font_bake.py` and the
dump/capture reports need **Pillow**; `build_audio.py` needs **NumPy**,
**soundfile** and **lameenc**. Everything else is Python stdlib plus the local
`assetlib`/`yuris` modules. Run tools from the repository root — several resolve
`work/` and `build/` relatively.

---

## 1. Pipeline

Order matters: `story.evn` defines the asset names, so the packers run after it.

### `ypf_extract.py <archive…> -o OUT [-k KEY]`

Extracts YPF members. `-o` is the parent directory; each archive is written
under its own stem, so `-o work/raw` plus `bn.ypf` produces
`work/raw/bn/ysbin/…`. `-k` overrides the guessed name key for an archive that
does not follow Euphoria's convention (see `docs/FORMATS.md` §1).

### `ypf_list.py <archive> [--grep TEXT] [--limit N] [--ext .ext]`

Lists entry names, sizes and packed flags without extracting bodies. Use it to
answer "is this name in the pack" before changing resolution code.

### `ystb_dump.py <ysbin dir> <script> [--limit N] [--grep TEXT] [--skip-init]`

Disassembles one scenario into command lines, resolving labels through the same
directory. `--skip-init` drops the generated prologue. This is the tool to reach
for when a line reads wrong on the PSP and you need the original op.

### `evn_build.py --ysbin DIR --out FILE [--entry LABEL] [--cg cg.ypf]`

The converter. Reads every `yst<digits>.ybn` in the directory (590 of the 597
files on disk), walks the reachable label graph and emits `EVN1` plus
`story.json` beside the output.

`--cg` is effectively required: without it, image operands stay engine keys
(`bg_0011a`) and `img.pak` will not contain them. With it, they become archive
paths (`bg/bg_0011a`).

Sprite slots are not character names. `es.sp.set.set` binds a slot
(`SP002`, `NEM`, `MB1`, …) and the *next* `es.sp.st.set` gives that slot its
image; `es.sp.del.set` deletes by slot. The runtime keys its cast on the
character instead, so the converter keeps a `slot → (character key, path)` map
and writes `SPR`/`SPR_OFF` with the character key. `es.sp.delall`/`delall2`
become one `SPR_OFF` per bound key. A delete whose slot was never used in this
scene emits nothing, which is correct: there is no cast entry to retire.

On entering a new script the converter also drops the previous script's cast,
but only keys the incoming script never draws. A blanket clear looks tidy and is
wrong: of the 453 chapter entries, 162 never draw a sprite at all and rely on the
stage persisting, 291 do draw, and only 4 delete before their first set. The
`keep` set comes from a dry run of the same walk, because the still-frame name
(`es.sp.st.set`) carries across script boundaries.

### `build_assets.py --cg cg.ypf [--out build/img.pak] [--story build/story.json] [--jobs N] [--limit N] [--filter TEXT]`

Decodes the 1024×768 source PNGs from `cg.ypf` **straight out of the archive**,
crops full-frame art to 362×272 and re-encodes JPEG quality 88 with 4:4:4 chroma
(`subsampling=0` — flat colour fields with text on them smear badly at 4:2:0).
Sprites stay PNG because they keep alpha; they are cropped to the alpha bounding
box and scaled by `272/1024` first, because every stand canvas is 1024 px tall
with the feet on the bottom edge. Writes `PAK1`.

`--filter` is a substring match on the name; `--limit` stops after N images.
Both exist for fast iteration, not for release builds.

### `build_audio.py --pac GAMEDIR [--out build/snd.pak] [--story …] [--jobs N] [--limit N]`

`--pac` is the **folder** containing `vo.ypf`, `sn.ypf` and `se.ypf`, not one
archive. Decodes OGG, downmixes to mono, resamples to 44.1 kHz and encodes MP3
with LAME at 96 kbps (BGM), 48 (voice), 64 (effects) — the sample rate is set
explicitly because LAME otherwise keeps the input rate. Writes `PAK1` with no
frame index.

### `font_bake.py --ttf <path> [--size 14] [--out build/font.bin]`

Renders the glyph set into a 512-wide coverage atlas. `--size` defaults to 16
but this port builds at **14**: the dialogue box is 96 px tall and four 19 px
rows plus an 18 px speaker row have to fit. Writes `FNT1`.

### `stage_release.py`

Assembles `release/PSP/GAME/EUPHORIA/` from `psp/EBOOT.PBP` and `build/`, then
re-parses the **staged copies** — EVN1 header and blob bounds, both PAK1
headers, the FNT1 table — mirroring what the runtime loader checks. A truncated
copy is the failure this exists to catch. Idempotent: unchanged files are kept.

### `verify_paks.py`

Walks `story.evn`, resolves every BG/EV/SPR/VOICE/BGM/SE operand against
`img.pak` and `snd.pak`, and prints `resolved N asset references` plus
`no dangling references`, or the list of misses. Current count: 21,012. Run it
before staging; the PSP cannot tell you which image failed, only that the frame
is black.

### `evn_vm.py <story.evn> [--at PC] [--quiet]`

Reference interpreter for `EVN1`: same dispatch, text to stdout. Run to the end
of the stream as a converter regression check (it prints `[END]`). `--at` jumps
to an op offset first, which is how save-resume behaviour is reproduced on the
host.

### `vm.py <ysbin dir> [label] [--steps N] [--dump-expr]`

Reference interpreter for the **original** `YSTB` bytecode, with the
`<marker><u16 index>` variable model. Used before the port existed to validate
conversion semantics; still the tool for "what would the PC build have done
here".

### `build_host.sh`

Compiles `tools/hostvm/hostvm.c` + `story.c` + `font.c` against a shim, giving a
native `hostvm` that runs an `EVN1` file without PPSSPP. Faster than a PBP round
trip for converter changes. Not part of the release path.

---

## 2. Diagnostics

Every one of these reads a build, a dump or a capture and prints text. The
reason they exist is in `docs/TESTING.md`.

| Tool | Reads | Answers |
| --- | --- | --- |
| `fbdump_report.py <bmp>` | `EUPHORIA_FB_DUMP` BMP (512×272) | text bands, max x, overflow past column 480 |
| `fb_art_ink.py --dir GAMEDIR` | every `fb_*.bmp` in a game dir | lit pixels inside the art box (x 59–420, y 0–175); `0` means nobody is on stage, so a deleted sprite cannot hide |
| `bmp_stats.py <bmp>` | same | numeric summary + ASCII luminance map |
| `menu_cursor.py <bmp>` | a menu dump | where the highlighted row is, by the speaker colour `(255,214,126)` |
| `shear_probe.py <bmp>` | the texture probe | scanline-lag correlation; a correct blit peaks at lag 0 |
| `frame_report.py <png>` | a window capture | letterbox bounds, then each text line as a row band |
| `shot_report.py <png>` | a window capture | brightness structure of the whole frame |
| `grab_window.ps1` | live window | capture that works when the window is composited/occluded (`PrintWindow`) |
| `grab.ps1` | live window | plain capture, whole screen fallback |
| `watch_window.ps1` | live window | repeated captures, reports frame-to-frame difference (is it still animating?) |
| `run_pbp.ps1 -Pbp FILE -Seconds N -Tag NAME` | PPSSPP | boots a PBP and reports whether the host process died |
| `try_boot.ps1` | PPSSPP | older, smaller boot check |
| `mp3_check.py` | `snd.pak` | first-frame version/layer/bitrate/sample rate — catches an encoder setting that `sceMp3` will reject |
| `clip_probe.py <name>` | `snd.pak` | header bytes, tail bytes and stream bounds of one clip |
| `blob_bad.py` | `story.evn` | UTF-8 decode failures in the string blob, with context |
| `blob_charset.py` | `story.evn` | every non-ASCII codepoint the story uses |
| `evn_window.py <start> <count>` | `story.evn` | ops around one pc, decoded with `story.c`'s rules |
| `ystb_dump.py --grep` | `.ybn` | the same question, one layer up |

Host input injection (`press_keys.ps1`, `psp_press.ps1`, `sweep_keys.ps1`,
`drive_pad.ps1`) is kept because it may work on another machine. It does not
work on this one: PPSSPP loses the foreground, and a successful
`SetForegroundWindow` does not mean the key arrived. In-game input is verified
with `-DEUPHORIA_PAD_SCRIPT` instead.

---

## 3. Probes and experiments

Kept for the record. Read them when a format question comes up again; do not
assume they run unmodified against the current tree.

| File | What it settled |
| --- | --- |
| `ylsb_probe.py`, `ylsb_probe2.py` | recovered the `YSLB` label-record layout by brute force |
| `_probe_choice.py` | where choice targets land after conversion |
| `_probe_diff.py` | diffs the builder's op stream against an independent walk of the serialised bytes; first divergence |
| `_probe_end.py` | why the stream hit `ENDGAME` while a label followed |
| `_probe_voice.py` | mismatch between script voice keys and pack voice names |
| `_probe_snd.py`, `lame_probe.py` | encoder settings vs what `sceMp3` accepts |
| `_probe_image.py`, `psp/_textest`, `psp/_minimal` | isolated black screen: clear-only control, then one textured quad |
| `tools/_scemp3.cpp`, `_scemp3_1204.cpp`, `_simpleaud.*` | PPSSPP's GPLv2 `sceMp3` / `sceAudio` implementation, read to match emulator sampling behaviour — PSP-side reference, not Yu-RIS code |

### Build scripts

| Script | Result |
| --- | --- |
| `rebuild_psp.sh` | clean release `psp/EBOOT.PBP`, empty `EXTRA` |
| `build_variant.sh "EXTRA=…"` | any variant → `psp/EBOOT-DIAG.PBP` |
| `build_psp.sh [make args]` | incremental `make` with output trimmed to the tail |
| `rebuild_diag.sh`, `build_diag.sh "<defines>"` | diagnostics build with every object unoptimised |
| `rebuild_trace.sh` | trace build → `psp/EBOOT-TRACE.PBP` |
| `try_stage.sh "OPT=…"` | one `-DEUPHORIA_STAGE` variant, reports how far the markers got |
| `bisect_opt.sh "<objs>"` | everything at `-O2`, named objects at `-O0`; localises a codegen fault |
| `disasm.sh`, `disasm_elf.sh <sym…>`, `disasm_mem.sh` | disassembly of objects / the ELF / `mem.c` at two `-O` levels |
| `fault_sym.sh <pc>` | resolves a PPSSPP fault address (PRX base `0x08804000`) to a symbol |
| `coverage.sh` | hostvm through several branch seeds, checks each run reaches code end |
| `make_minimal.sh`, `make_textest.sh` | the two control homebrews |
| `install_pspdev.sh` | installs the toolchain tarball into `~/pspdev` |
| `lsbin.sh`, `dis.sh`, `try_stage.sh` | small helpers kept from debugging |
