# Testing and evidence

How every claim in `README.md` and `PROGRESS.md` was made. Read this before
adding a claim that starts with "should work": the project has one rule, and it
is that a statement about runtime behaviour comes from an artifact, not from
reading the code and believing it.

Two reasons the rule exists. The PSP has no console the guest can write to, and
PPSSPP's stderr belongs to the emulator, so a failed assumption produces a black
screen and nothing else. And this port was written by reading disassembly of
somebody else's engine — the number of things that looked correct in source and
were wrong on screen is most of the bug list.

---

## 1. The evidence ladder

Cheapest first. Do not skip a rung because the rung below it looks trivial.

| Rung | Method | Answers | Cost |
| --- | --- | --- | --- |
| 1 | host build (`build_host.sh`) | does the converter produce a stream that terminates? | seconds |
| 2 | `-DEUPHORIA_STAGE` | how far did boot get before it died? | ~1 min |
| 3 | `-DEUPHORIA_TRACE` | which op, which frame, which argument | ~2 min |
| 4 | `-DEUPHORIA_FB_DUMP` | what did the framebuffer actually contain? | ~2 min |
| 5 | `-DEUPHORIA_PAD_SCRIPT` | does input reach the guest state machine? | ~3 min |
| 6 | `-DEUPHORIA_MENU_PROBE` | does the menu/dialogue path render? | ~3 min |

Rungs 2–6 need a PSP build. Rung 1 does not, and it catches more than it
deserves credit for: `tools/evn_vm.py` and `tools/hostvm/hostvm` walk the exact
stream the PSP will walk, and `tools/verify_paks.py` resolves every asset name
in it. A build that fails at rung 1 never needs to be staged.

### What each rung cannot tell you

- Host VM: nothing about memory, timing, `sceMp3`, or the GU.
- `EUPHORIA_STAGE`: where it stopped, never why.
- `EUPHORIA_TRACE`: correct up to the point the trace itself changes the
  timing. Five synced writes per frame turn a 60 Hz loop into a slideshow, so
  `EUPHORIA_TRACE_LIGHT` exists to drop per-frame logging and keep the
  story-level log. It also *skips the title* and walks the script, which is
  what makes a run measurable; `TRACE=1 EXTRA=-DEUPHORIA_NO_AUTOPLAY` keeps the
  title path so the front end's `bgm` and menu blips show up in the log.
- `glyph miss U+XXXX` lines: the atlas has no glyph for that codepoint and no
  transliteration either. One line per distinct codepoint, per run. Zero miss
  lines over a long autoplay is the assertion that the text is fully drawable.
- `EUPHORIA_FB_DUMP`: what was composed, not what was displayed. It writes
  `fb`, before the GU sees it. A correct dump with a black screen means the
  fault is in `display.c` or below.
- `EUPHORIA_PAD_SCRIPT`: that the guest reacts correctly to synthesized
  button state. It does not test the pad driver.
- `EUPHORIA_MENU_PROBE`: that the drawing code runs against a fixed line. It
  does not test the story stream.

---

## 2. Getting a build out

```bash
# release (must be this, not a variant, when measuring)
wsl -- bash "/mnt/c/.../euphoria-psp/tools/rebuild_psp.sh"

# any diagnostic variant, staged as EBOOT-DIAG.PBP
wsl -- bash "/mnt/c/.../euphoria-psp/tools/build_variant.sh" \
    "EXTRA=-DEUPHORIA_STAGE -DEUPHORIA_FB_DUMP"

# stage into release/PSP/GAME/EUPHORIA and re-check every header
python tools/stage_release.py
```

Every diagnostic define compiles out of a release build, so a shipped
`EBOOT.PBP` contains none of these strings. That is checkable:

```powershell
Select-String -Path psp\EBOOT.PBP -Pattern 'EUPHORIA_' -SimpleMatch
```

Nothing. If that matches, the build is not a release.

### Deploying over a running emulator

PPSSPP holds the memstick file open. Overwriting `EBOOT.PBP` while it runs
leaves a truncated binary that fails to boot with a generic error, which looks
exactly like a code fault.

```powershell
Stop-Process -Name PPSSPPWindows64 -ErrorAction SilentlyContinue
Start-Sleep -Seconds 3
Copy-Item psp\EBOOT.PBP 'D:\PSP\GAME\EUPHORIA\EBOOT.PBP' -Force
```

Verify by hash, not by timestamp:

```powershell
Get-FileHash psp\EBOOT.PBP, 'D:\PSP\GAME\EUPHORIA\EBOOT.PBP' -Algorithm SHA256
```

Source, staged and deployed must be three identical hashes. The release this
document describes is
`DA430E6C8C2DF46F0B0EB46B6FFB81DFEC0F32B34462ECC38BD94653E7095833`.

---

## 3. Stage markers

`trace_stage(n)` is the cheapest locator that can sit on an almost-untouched
release build: no thread, no per-frame work, one memstick write per *change* of
value, into `ms0:/PSP/GAME/EUPHORIA/stage.log`. A build that dies silently
leaves the last marker it reached.

```c
trace_stage(0x2005);   /* story.evn loaded */
```

Three implementations, selected by define:

| Define | `trace_stage` becomes | Log |
| --- | --- | --- |
| none | nothing | — |
| `EUPHORIA_STAGE` | `stage_mark()` | `stage.log`, on change |
| `EUPHORIA_TRACE` / `HEARTBEAT` | `g_stage = n` | `trace.log` / `hb.log`, from the watchdog |

Markers below `0x2000` are the per-present ones (`0x10xx`/`0x11xx`) and are
deliberately *not* logged on change — six files per frame is not a log.

### Marker map

| Range | Meaning |
| --- | --- |
| `0x1001`–`0x1006` | `present()` stages |
| `0x1100`–`0x1102` | GU draw-array stages inside a present |
| `0x2001` | gfx framebuffer allocated |
| `0x2002` | GU initialised |
| `0x2003` | font loaded |
| `0x2004` | `img.pak` opened |
| `0x2005` | `story.evn` loaded |
| `0x2006` | audio init attempted |
| `0x2007` | entering the story loop |
| `0x2101`–`0x2103` | `gfx_init`: texture buffer, framebuffer, scene buffer |
| `0x3000 \| kind` | one op executed, `kind` = `EVN_*` |
| `0x4001` | choice menu opened |
| `0x4101`–`0x4103` | choice frame stages |
| `0x4300 \| i` | choice option `i` drawn |
| `0x4401` | `wait_advance()` entered |
| `0x4501`–`0x4505` | compose/present stages while a choice is up |
| `0x4601`–`0x4602` | display present stages while a choice is up |
| `0x4701`–`0x4707` | `display_present()` stages |
| `0x4801`–`0x4806` | menu-probe steps |
| `0x4B00 \| sel+2` | pause-menu selection under the pad script |
| `0x4C01` | boot loop reached the title |
| `0x4D00 \| level*16+speed` | config state after edits |
| `0x4E00 \| (sel&0xF)<<4 \| loaded` | title selection; bit 0 = Continue restored the saved pc |
| `0x9001`–`0x9002` | shutdown stages |

### Reading the map

Boot that never reaches `0x4C01`:

- stops before `0x2103` → the `-O2` codegen fault in `mem.c` (invariant 3 in
  `docs/RUNTIME.md`); confirm the build is `OPT=-O1`.
- stops at `0x2004` → a missing or truncated `img.pak`.
- stops at `0x2005` → bad `EVN1` header; `stage_release.py` would have caught
  it, so suspect the copy.

Title reached but the story never starts → `0x2007` absent means `run_story()`
was never entered from a menu selection; `0x4701`–`0x4707` repeating means it
is drawing, and the fault is in op dispatch.

### `-DEUPHORIA_HEARTBEAT`

The narrow version: no text log, just a second thread stamping
`hb <beat> pc=0x<stage>` into `hb.log` every 500 ms. It perturbs the emulated
program far less than a full trace, so it can be laid over an otherwise release
build to find where one dies.

The two fields separate two different faults:

- `beat` keeps climbing, `pc` stuck on one marker → the guest thread is alive
  but blocked. Look at what that marker precedes (usually a vblank wait or a
  menu loop waiting for input).
- `beat` stops climbing → the scheduler itself is gone. That is a crash or a
  hang in kernel time, not a logic stall.

`EUPHORIA_TRACE` without `EUPHORIA_TRACE_LIGHT` also logs every frame, which is
the wrong tool for a timing problem.

---

## 4. Framebuffer dumps

`fb_dump_bmp(index)` writes `ms0:/PSP/GAME/EUPHORIA/fb_%03d.bmp`, a 512×272
24-bit BMP straight from `fb` — before the GU, before the display. That is why
they settle questions the screen cannot: a shear, a channel swap, or a missing
band is visible in the bytes, whereas a 480-wide screenshot mixed with scaling,
letterboxing and the emulator's own filtering is not.

### Index allocation

| Index | Writer |
| --- | --- |
| `0`–`7` | rolling, `(tick / 300) % 8` in the story loop (and `(tick / 120) % 8` in the probe loop) |
| `10`–`18` | `EUPHORIA_MENU_PROBE` steps: two title states, toast, two config states, two pause states, page 1, page 2 |
| `19` | `EUPHORIA_MENU_PROBE` glyph check: the codepoints the atlas lacks on line 1, the same count of `?` on line 2. Identical pixels would mean the transliteration fallback is dead |
| `20`, `21` | `cue_page`: page 1 complete, then page 2 |
| `22`, `23`, `24` | `cue_pause`: pause menu with Save selected, the "Game saved." toast, the line repainted after Resume |
| `25`–`27`, `29` | `cue_title`: config screen, edited config, pause menu from a loaded save, title with Continue selected |
| `28` | `toast()`, under `FB_DUMP` + `PAD_SCRIPT` — taken inside the toast because the caller repaints before the next poll |

`fb_020`/`fb_021` are the pair that proved the text fix: same line, four rows
on the page, page counter reading `1/2` then `2/2`. `fb_024` is the pair-mate of
`fb_020` — it shows the *same* line after a save/resume round trip, which is how
the pad-desync bug was proven fixed rather than assumed.

### Reading a dump

Images are not visible to every reviewer, and "looks fine" is not evidence. Use
the numbers:

```powershell
python tools\fbdump_report.py fb_020.bmp     # text bands, max x, overflow past 480
python tools\bmp_stats.py      fb_020.bmp    # summary + ASCII luminance map
python tools\menu_cursor.py    fb_011.bmp    # highlighted row, by speaker colour
python tools\shear_probe.py    fb_shear.bmp  # scanline lag; correct = peak at 0
python tools\fb_art_ink.py     --dir "…\PSP\GAME\EUPHORIA"   # lit pixels in the art box
```

`fbdump_report.py` is the one that mattered most: it reports the rightmost
written column. Anything past 480 is in the underscan region and will be
invisible on hardware even though PPSSPP renders it.

`fb_art_ink.py` answers "is a character still on stage" without eyes. Only
sprites are drawn over the letterboxed backdrop, so on a black background the
art box (x 59–420, y 0–175) must measure **0** lit pixels when the cast is
empty. That is how the ghost-sprite fix was proven: after `MIY` is deleted at
pc `0x18D2` (the delete itself at `0x18DC`), the dumps taken on black
backdrops (`fb_004`, `fb_005`) report
`art_lit=0`, and the next cast member on stage (`fb_006`, `NAT`) measures
`art_lit=9208` in a 129-px-wide box — her, not the dead girl.

---

## 5. Scripted pad input

Host key injection does not work on this machine. PPSSPP loses the foreground,
`SetForegroundWindow` succeeds without the key arriving, and a run that
"pressed Cross" is indistinguishable from a run that pressed nothing.

So input is injected *inside* the guest. `-DEUPHORIA_PAD_SCRIPT` replaces the
`sceCtrlPeekBufferPositive` read in `poll_pad()` with a cue table: a list of
`(frame, buttons, dump_index)` entries. Everything downstream — `pressed()`,
`pad_prev`, the menu callbacks — is the same code path as real input, which is
what makes it valid evidence rather than a mock.

A confirmed run reports:

| Marker | Means |
| --- | --- |
| `0x4B03` | pause menu, third item selected |
| `0x4D34` | config: volume 75%, text speed Fast |
| `0x4E11` | title, Continue selected, save restored |
| `fb_024` | the line repainted after Resume |

If a cue fires and no marker follows, the break is between `poll_pad()` and the
handler. If no cue fires, the script never advanced — check the frame numbers,
not the menu code.

### Pacing and audio boundaries

The trace autoplay advances one op per frame, so a voice line is replaced before
its clip can finish and the soundtrack (which waits for a silent boundary) never
starts. `-DEUPHORIA_AUTOPLAY_DELAY=<ms>` holds each advance for that long, which
reproduces a player reading between presses:

```
build_variant.sh "TRACE=1" "EXTRA=-DEUPHORIA_AUTOPLAY_DELAY=1500"
```

A paced run is the only automated evidence for the audio boundary rules. Expect,
per gap, in `trace.log`:

| Line | Means |
| --- | --- |
| `audio: oneshot end <clip>` | the clip length was reached and the stream was released |
| `audio: bgm apply '<track>'` | the parked soundtrack change ran on the silent boundary |
| `audio: bgm play bgm/<track> mp3=0` | the soundtrack took handle 0 afterwards |
| `audio: oneshot reserved=1` | the next line correctly took handle 1 |
| no `evicted` / `still held` lines | nothing was cut to make room |

A non-paced autoplay run proves the opposite thing — that text, glyphs and
pagination are clean — and is expected to show `oneshot plays > 0` with `oneshot
end 0`. The per-block `fed=<n>/<size>` field exists to catch a clip that never
reaches its own length; `fed` above `size` is the infinite-loop signature.

### `pressed()` is an edge

`pressed(button)` compares `pad` against `pad_prev`. Two identical presses with
no idle frame between them collapse into one. Scripted cues must therefore
insert a frame with no buttons between presses, and a real user mashing Cross
faster than a frame will get the same behaviour. This is the input model, not a
probe defect.

---

## 6. Regression checks worth running

| Check | Command | Expected |
| --- | --- | --- |
| converter terminates | `python tools/evn_vm.py build/story.evn` | walks to `[END]`, no pc printed |
| assets all resolve | `python tools/verify_paks.py` | `resolved 21012 asset references`, then `no dangling references` |
| staged copies intact | `python tools/stage_release.py` | EVN1/PAK1/FNT1 headers print `ok` |
| UTF-8 blob clean | `python tools/blob_bad.py` | no decode failures |
| MP3 accepted by `sceMp3` | `python tools/mp3_check.py` | MPEG-1 Layer III, 44.1 kHz |
| branch coverage | `wsl -- bash tools/coverage.sh` | every seed reaches code end |
| sprite release is real | `python tools/fb_art_ink.py --dir …\EUPHORIA` | `art_lit=0` on dumps where the trace says no cast is active |
| no diagnostics in release | `Select-String -Path psp\EBOOT.PBP -Pattern 'EUPHORIA_'` | no match |

The first five are cheap and should run before every staging. `coverage.sh`
drives `hostvm` through several branch seeds; it is the only check that exercises
paths the default playthrough never reaches.

---

## 7. Things this method cannot establish

- **Real hardware.** Every run described here is PPSSPP. Memory pressure,
  memstick throughput and `sceMp3` behaviour on a real PSP-3000 or Go are
  unproven. Known issue 1.
- **Long sessions.** Nothing has been left running for hours; the image slots
  are static so this is probably fine, but "probably" is not a rung on the
  ladder.
- **Correct-but-ugly.** The dump says the text fits and the picture is not
  sheared. It cannot say the 362-px pillarbox looks acceptable to a person.
- **Memory faults masked by the emulator.** `IgnoreBadMemAccess = True` in the
  PPSSPP config is what lets this port run at all during development; it also
  hides reads that would crash hardware. Turning it off is a real test, and one
  that has not been done.
