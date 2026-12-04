# docs/ — what is in here and why open it

Four reference documents plus this index. They are not tutorials: each one
answers a class of question that `README.md` and `PROGRESS.md` only gesture at.
Everything in them was read back off the artifacts in this repo, not remembered.

Read this page when you know you need *a* document but not which one.

---

## [`FORMATS.md`](FORMATS.md) — the bytes

**Documents:** every on-disk format the project touches, field by field, with
offsets. Three are Yu-RIS formats recovered by inspection (`YPF`, `YSTB` and its
siblings, plus the `YSCM`/`YSLB`/`YSCF` side files); four are formats this port
invented (`PAK1`, `FNT1`, `EVN1`, `save.dat`), plus the PC-only `story.json`
report. Name obfuscation, the per-script XOR key, the EVN1 opcode table, the
save file grammar — all of it.

**Read it when:** you are writing a parser, a packer or a loader; a file will not
open; a converter disagrees with the runtime; or you need to know whether a field
means what its name says.

**Why it is worth the time:** the formats are undocumented upstream. This is the
only written record of why `YSTB` needs the XOR key read *before* the descriptors
are decrypted, why `PAK1` stores absolute data offsets, why `FNT1`'s
`line_height` is decorative rather than used, and how `EVN1` bounds jump targets.
Without it, the next person re-derives all of that from disassembly.

**It will not tell you** why a particular sprite is missing — that is a pipeline
question, see `TOOLS.md`.

---

## [`TOOLS.md`](TOOLS.md) — the pipeline

**Documents:** `tools/` split into the three things it actually contains —
pipeline (required to produce a playable build, in order), diagnostics (read
evidence out of a build or a capture), and probes (one-off experiments kept as a
record). Real CLI signatures with their flags, what each one writes, and which
dependencies it drags in.

**Read it when:** you are running the pipeline end to end, or you have a question
and need to know which of ~80 files can answer it without writing a new script.

**Why it is worth the time:** order matters and it is not obvious — `story.evn`
defines the asset names, so `evn_build.py` must run before the two packers, and
`verify_paks.py` must run before staging. The doc also says plainly which scripts
no longer run as-is, which saves an afternoon of debugging an experiment that was
never meant to be a tool.

**It will not tell you** whether a pack is correct — that is `verify_paks.py`
plus `TESTING.md`.

---

## [`RUNTIME.md`](RUNTIME.md) — the code

**Documents:** what `psp/src` does. Thread model, frame flow, per-module ownership,
the real memory budget, layout constants, and eleven invariants that each cost a
debugging session. Ends with a table of where a new feature (backlog, skip, config
persistence, save slots) would actually go.

**Read it when:** you are changing anything that draws, reads input, paginates
text, or plays audio — or you are about to "fix" something that looks wrong and
is not.

**Why it is worth the time:** several load-bearing decisions look like bugs.
Blue-high `RGB565`, the 512-wide framebuffer with per-row copies, `-O1` and the
`-O0` pins, the single wrap-then-paginate pass, the `pad_prev` resync after a
menu, and the two-player `sceMp3` cap. Change one without knowing why it is there
and you reintroduce the exact bug it fixed.

**It will not tell you** whether a change works — that is `TESTING.md`.

---

## [`TESTING.md`](TESTING.md) — the evidence

**Documents:** how every claim about runtime behaviour was made. The evidence
ladder from host VM up to framebuffer dumps, what each rung cannot tell you, the
full stage-marker map with failure diagnosis, dump-index allocation, the scripted
pad and its cue tables, and the regression checks worth running before staging.

**Read it when:** you are about to say "should work"; the screen is black and the
guest is still presenting; a menu press does nothing; or you want to know whether
a claim in the other docs is actually backed.

**Why it is worth the time:** this port has no console the guest can write to and
PPSSPP's stderr belongs to the emulator, so an unverified assumption produces a
black screen and no information. The doc is the difference between "I think the
text fits" and "the rightmost written column is 479 and four rows rendered." It
also states outright what the method *cannot* prove — real hardware, long
sessions, masked memory faults — so nobody inherits a false sense of coverage.

**It will not tell you** what a marker means mechanically — that is `RUNTIME.md`
plus the call site.

---

## Which one do I want?

| Question | Document |
| --- | --- |
| What is at byte 0x14 of this file? | `FORMATS.md` |
| Which tool makes `img.pak`, and in what order? | `TOOLS.md` |
| Why is the picture sheared / red-blue / cut off? | `RUNTIME.md` |
| Why did it die before the title? | `TESTING.md` |
| Why does the converter emit `JUMP` where the script had none? | `../PROGRESS.md` §2.1, then `FORMATS.md` §5 |
| How do I prove the fix? | `TESTING.md` |
| Can I add save slots? | `RUNTIME.md` §9 |
| What does `0x4D34` mean? | `TESTING.md` §3 |

For install, controls and build commands, start at [`../README.md`](../README.md).
For the project history, every bug and the open issues, [`../PROGRESS.md`](../PROGRESS.md).
