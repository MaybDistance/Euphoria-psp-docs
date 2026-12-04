# Runtime architecture

What `psp/src` does, module by module, and which decisions are load-bearing
rather than stylistic. Read this before changing anything in the render or
input path; several of these look like bugs and are not.

---

## 1. Shape of the process

One `EBOOT.PBP`, no PRX plugins, no kernel mode. Three threads:

| Thread | Created by | Job |
| --- | --- | --- |
| `main` | `module_start` | runs the story loop, draws, polls the pad |
| `audio` | `audio_init` (`audio.c`) | decodes and feeds both MP3 players |
| `watchdog` | `watchdog_start` (`main.c`) | heartbeat, so a hang leaves a trace instead of a silent freeze |

The renderer is software: everything is composed into a CPU framebuffer and
uploaded to the GE once per presented frame. There is no display list for scene
content, no GU vertex work per sprite, and no GPU blending.

### Frame flow

```
run_story()                 one story op per iteration, blocking where the op says so
  scene_compose()           backdrop → event → cast, into `scene` (only when dirty)
  draw_text_box()           UI strip over `fb`, composited from `scene`
  present()                 fb_dump_bmp (diagnostic), then display_present(fb)
  sceDisplayWaitVblankStart()
```

`gfx_copy_rows(y0, y1)` is the bridge from `scene` to `fb`: on a full repaint it
copies all 272 rows, on a typewriter frame only the dialogue-box strip
(`BOX_Y..SCREEN_H`) is rebuilt. That split is why a visual novel does not burn
the CPU redrawing a still image sixty times a second.

---

## 2. Modules

| File | Lines | Owns | Does not own |
| --- | --- | --- | --- |
| `main.c` | 1,694 | boot, title/pause/config menus, text pagination, save/load, input, probes | bytecode parsing |
| `story.c` | 277 | `EVN1` loader, op decode, labels/jumps, choice extraction | rendering |
| `audio.c` | 769 | `snd.pak`, two `sceMp3` players, mixing, master gain | decoding formats |
| `gfx.c` | 255 | framebuffer, blits, alpha blend, glyph blit, dim | GU, textures |
| `display.c` | 131 | GU init, texture upload, the one quad | composition |
| `font.c` | 254 | `FNT1` load, glyph lookup, UTF-8 decode, missing-codepoint transliteration | rasterising |
| `image.c` | 130 | JPEG → RGB565 + alpha plane via `stb_image` | packing |
| `pak.c` | 155 | `PAK1` open, hash index, random read | keeping data cached |
| `trace.c` | 125 | stage markers, per-op trace, heartbeat files | deciding what to log |
| `mem.c` | 56 | `alloc_aligned` out of line | general allocation |
| `common.h` | 92 | layout constants | — |

Rule of thumb: `main.c` knows the game, everything else knows a format or a
device.

---

## 3. Memory

Static and heap, exactly where a size is knowable:

| Item | Bytes |
| --- | --- |
| `fb` 512×272 RGB565 | 278,528 |
| `scene` 480×272 RGB565 | 261,120 |
| 2 full-frame slots, 362×272 RGB565 each | 393,856 |
| 6 cast slots, 362×272 RGB565 + alpha plane each | 1,772,352 |
| `story.evn` resident (whole file) | 2,918,501 |
| font atlas + table (`font.bin`) | 26,816 |
| GU texture 512×512 RGB565 (square-power-of-two) | 524,288 |
| code, stacks, MP3 stream buffers | ~0.5 MB |

Those sum to about 6.7 MB steady state, and it is not the peak: `image_load()`
asks `stb_image` for a decoded RGBA buffer before packing down to RGB565, which
is another 362 × 272 × 4 ≈ 394 KB alive during one load, on top of the copy it
is replacing.

Peak has not been measured on hardware or in the emulator — known issue 1. What
is known is the shape: the story stream plus six decoded sprites dominate, and
`snd.pak` contributes nothing, because `audio.c` seeks to a clip and streams
frames straight from the file. That is the only reason a 480 MB audio pack is
viable at all.

Images are decoded into a slot and stay decoded for as long as the slot is
active; `load_image()` releases the previous image before decoding the new one,
and sprites are never decoded per frame.

---

## 4. Layout constants

Defined in `common.h`; every drawing coordinate derives from them.

| Constant | Value | Why |
| --- | --- | --- |
| `FB_W`, `FB_H` | 512, 272 | texture must be power-of-two wide; 480 is the visible part |
| `SCREEN_W`, `SCREEN_H` | 480, 272 | actual display |
| `ART_W`, `ART_H` | 362, 272 | 1024×768 scaled by height; 4:3 preserved |
| `ART_X` | 59 | `(480 − 362) / 2`, the pillarbox |
| `TEXT_BOX_H` | 96 | 18 px speaker + 4 × 19 px body |
| `TEXT_LINE_H` | 19 | body row advance; the baked font's `line_height` is 21 and is not used for layout |
| `TEXT_LINES` | 4 | pages per line |
| `CHAR_SLOTS` | 6 | simultaneous characters |
| `MAX_CHOICES` | 10 | pause-free choice menus |

---

## 5. Invariants

These each cost a debugging session. Changing one without re-running the
matching check will reintroduce the bug it fixes.

1. **`RGB565()` is blue-high.** The GE's `PSM_5650` puts red in the five least
   significant bits. Packing the x86 way round gives a perfectly sharp,
   correctly scaled, red/blue-swapped picture. Check: clear the screen with a
   colour whose only set bits are low and confirm it renders red.
2. **`FB_W` is 512 and every row copy is per-row.** A flat `memcpy` of a
   480-wide scene into a 512-wide framebuffer shears the image by 32 px per
   row. Check: `tools/shear_probe.py` must peak at lag 0.
3. **`-O1`, and `image.o`/`audio.o` at `-O0`.** At `-O2` this toolchain
   miscompiles `alloc_aligned` in `mem.c`: NULL is returned with ~6.7 MB free
   and `gfx_init` aborts. Check: a `-DEUPHORIA_STAGE` build must pass `0x2103`.
4. **Text wraps once into `wrapped[192][256]`, then paginates.** Wrapping inside
   the draw loop is what dropped lines when the box was 92 px. Check:
   `fb_020`/`fb_021` show 4 lines and `1/2`/`2/2`.
5. **`wait_advance()` resyncs `pad_prev` after a menu closes.** Without it the
   Cross that selected Resume is still held, and the next page is consumed
   immediately on return. Check: `fb_024` repaints the same line after Resume.
6. **All data opens absolute (`ms0:`, then `ef0:`).** Relative opens fail with
   `SCE_KERNEL_ERROR_NOCWD` (`0x8002032c`) on this toolchain, which reads like a
   missing file. `data_file()` rotates its static buffers so several paths can
   be live at once.
7. **Two MP3 players, not three.** `sceMp3` caps concurrent handles at two on
   every target firmware. Voice and effects share the second player; a new
   request cuts the old one. That matches the original engine.
8. **Unknown opcodes end the scene.** Guessing would let the interpreter read
   text offsets out of the middle of an op. `JUMP` chains are bounded at
   100,000 hops per step and a self-jump terminates.
9. **A clip's end is decided by the runtime, not by `sceMp3Decode`.** The decoder
   rewinds its read position when a stream runs out: driving `stream_feed()` from
   the `srcpos` it reports turned every effect and voice line into an infinite
   loop (a 78,367-byte clip asked for 235,101 bytes). `stream_feed()` reads from
   `s->start + s->fed` and stops at `size`; `stream_mix()` ends the stream when
   the decoded-sample sum reaches `sceMp3GetFrameNum() × samples-per-frame`, with
   a 48-block drain fallback when the decoder reports no frame count.
10. **Handle indices must stay contiguous from zero.** `sceMp3ReserveMp3Handle`
   returns the count of live handles, not the lowest free index, so releasing
   handle 0 retires every index above it. `stream_close()` walks downwards
   releasing the cascade; a soundtrack change or loop restart is therefore parked
   (`pending_bgm`) or held (`stream->ended`) until the voice player is idle, so
   the music moves between lines instead of cutting one. `bgm_repair()` obeys the
   same rule.
11. **Cast entries are keyed by character, not by script slot.** `cast_set()` /
   `cast_unset()` match on the string the opcarries, and `EVN_SPR_OFF` is a
   `strcmp` against it — so `SPR` and `SPR_OFF` must carry the same name or the
   delete silently does nothing. The converter emits the character key
   (`MIY`) for both, resolving the script's slot (`SP002`) through its own
   `slot → key` map. Check: a traced run logs `cast off MIY` and the art box of
   the next empty scenes measures 0 lit pixels (`tools/fb_art_ink.py`).

---

## 6. Text pipeline

```
set_line(speaker, body)
  wrap_body()      body → wrapped[192][256], counted once
  load_page(0)     first 4 lines into line_text[]
reveal_next()      UTF-8 aware, 1–4 glyphs/frame from config
body_complete()    all glyphs shown on this page?
wait_advance()     Cross: complete page → next page → return to story loop
```

`set_line()` deliberately keeps `line_source` — the unwrapped original — because
`save.dat` stores the source line, and reload must be able to re-wrap it at the
same width.

`wrap_text()` walks codepoints, not bytes, and resumes a broken line from the
address the line started at plus the byte index it cut at. Doing it any other
way (adding the cut index to a cursor that has already walked past the
overflowing codepoint) lands mid-UTF-8 and the decoder emits the continuation
bytes as `U+0080..U+00BF` — that is what a mangled `“` or `’` in a screenshot
looks like. The no-space branch flushes and retries the same codepoint, so a
word wider than the box moves to the next line instead of losing a character.

Limits: 2,048 B per source line, 256 B rendered per wrapped line, 192 wrapped
lines. Overlong input truncates silently (known issue 11). The longest reply in
`story.evn` wraps to 11 lines, i.e. three pages.

---

## 7. Menus, save, config

All three live in `main.c` and share `menu_loop()`, which is a callback table:
title, pause, config. Cursor movement is Up/Down, confirm is Cross, and cancel
(where it is allowed) is Start or Triangle — Circle is not bound anywhere. The
config screen is the exception: Left/Right change the value, Cross leaves, and
`menu_loop()` is not involved.

Output devices are deliberately minimal:

- Title: `main_menu()` — four items, no art. It starts `bgm/bgm01` as a title
  theme so the front end is audible before any script runs; the first scene's
  own `mac.bg` replaces it. There is no dedicated title asset in the packs.
- Pause: `pause_menu()` — five items, overlays a dimmed frozen frame.
- Feedback: every `menu_loop()` cursor move plays `se/SE_001`, confirm
  `se/SE_009`, cancel `se/SE_002`. They share the oneshot player with voices,
  so a menu blip can cut a line that is still playing — same as the original
  engine losing an effect to a voice.
- Config: `config_menu()` — volume in 25% steps, text speed 1–4; both are
  session-only because nothing writes a config file yet.

`save_state()` writes the op that produced the visible line, plus backdrop,
event, cast and the source line. `load_state()` resets the scene, re-loads each
named asset, seeks and replays that line from page 0. Audio state is *not*
written — see known issue 2.

---

## 8. Input

`poll_pad()` is the single entry point. It reads `sceCtrlPeekBufferPositive`
into `pad`, and the diagnostic `-DEUPHORIA_PAD_SCRIPT` build replaces that read
with a cue table. Everything downstream — including `pressed()`, which is a
rising-edge test against `pad_prev` — behaves the same either way, which is why
scripted input is valid evidence.

`pressed(button)` is an edge, not a level. Two identical presses in a row need
an idle frame between them or they collapse into one. That is a property of the
input model, not of the probe.

---

## 9. Where new features go

| Feature | Touch |
| --- | --- |
| Backlog | `main.c`: ring buffer in `set_line()`, scroll view reusing `draw_menu_screen()` |
| Skip | `reveal_next()` fast path + immediate page advance in `wait_advance()` |
| Config persistence | new `config.dat` beside `save.dat`, read at boot in `main()` |
| Title art/music | `build_assets.py`/`build_audio.py` addition, then `main_menu()` (the menu already plays `bgm/bgm01`, so a dedicated title track is a one-line name change) |
| `EVN_WAIT` | `story.c` already returns `EVN_WAIT`; give `run_story()` an interruptible vblank bound |
| Save slots | `save_state()`/`load_state()` take a slot index and a path suffix; write-temp-then-rename |
| BGM restore on load | record the active BGM name in `save.dat`, call `audio_bgm()` after `load_state()` |
| Ef0 save fallback | reuse the `ms0:`/`ef0:` probe from `data_file()` for `SAVE_PATH` |

Anything that adds a draw step in the story loop must decide whether it dirties
`scene` or only `fb`; dirtying `scene` costs a full 480×272 recompose, so
per-frame UI belongs in the `fb` strip.
