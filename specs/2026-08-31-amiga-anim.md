# Play198x Amiga ANIM — bounded contract

**Status:** Approved 2026-08-31 by
[play198x/play198x#57](https://github.com/play198x/play198x/issues/57).
Amended 2026-11-30 with the corpus measurements from
[#58](https://github.com/play198x/play198x/issues/58): frames with no
timing, HAM and EHB presentation, and uninitialised frame headers. See
[Measured cohort](#measured-cohort).

**Continues:**
[`2026-08-25-data-driven-core-design.md`](2026-08-25-data-driven-core-design.md).

**Goal:** add one historically useful time-based visual format without turning
Play198x into a general video decoder or an Amiga emulator.

## Why this slice is justified

The decision was tested against media rather than inferred from the existing
ILBM decoder.

- The local TOSEC catalogue contains 1,124 Amiga "Animations and Videos" disk
  images. This is a collection count, not a claim that every disk contains an
  ANIM file.
- One deliberately ordinary disk, `'copter Animation`, contains three
  `FORM ANIM` files. FFmpeg decodes them as 64, 36, and 21 frames at 320×256.
- Every delta frame in those files uses operation 5, default interleave
  (`0`, meaning two buffers), and store rather than XOR. That gives the first
  implementation a real 118-delta cohort instead of a format-shaped guess.
- FFmpeg's IFF demuxer and `iff_ilbm` decoder independently decode ANIM and can
  emit a checksum per frame. Differential validation is therefore practical.

This is stronger evidence than the alternatives presently offer. AY and the
bounded callable-PSID slice already exist; another code-driven audio format
would begin a new host and corpus investigation. A CLI has broad potential,
but its consumers and stable output contracts are not yet evidenced. ANIM adds
the missing time-based visual class and lets the later CLI design observe that
class rather than anticipate it.

## Accepted cohort

The first slice accepts only files with this shape:

- outer `FORM ANIM`;
- a complete initial `FORM ILBM` frame;
- subsequent `FORM ILBM` frame records containing `ANHD` and `DLTA`;
- `ANHD.operation == 5` (byte vertical delta);
- `ANHD.interleave == 0`, the format's default two-frame interleave;
- `ANHD.bits == 0`, store operation;
- 1–8 planes, fixed dimensions and display mode;
- frame timing from `ANHD.reltime`, in 1/60-second jiffies, with `0` read as
  described under [Playback contract](#playback-contract);
- optional per-frame `CMAP` changes.

A frame whose `ANHD` pad bytes (`pad0` and the 16 trailing bytes) are not all
zero was written from a header that was never cleared. Its `interleave` and
`bits` fields are ignored and the frame is read as operation 5, store, with
the default two-frame interleave. This is how SPARTA's own ShowANIM 4.2 and
FFmpeg both play such files; see [Measured cohort](#measured-cohort). When the
pad bytes are zero, `interleave` and `bits` are honoured, and anything other
than `0` and `0` is refused as below.

An empty `DLTA` changes no pixels. Commodore's *Amiga Desktop Video Master*
animation disk cycles a palette that way, pairing a zero-length `DLTA` with a
new `CMAP` in every frame, and FFmpeg reads it the same way. A `DLTA` that is
not empty but too short for its plane pointers is malformed.

Unknown ancillary chunks are skipped with ordinary IFF bounds checking.
Palette changes apply to the displayed frame without changing the indexed
bitmap buffers.

The following are identified and refused, not decoded approximately:

- operations 1–4, 6–8, and 74;
- interleave 1 ANIM brushes and any interleave other than the default, in a
  frame whose pad bytes are zero;
- XOR deltas or other non-zero `bits` combinations, in a frame whose pad
  bytes are zero;
- HAM8 (8-plane HAM), until a measured cohort justifies it;
- geometry or display-mode changes after the initial frame;
- embedded audio such as `SBDY`;
- malformed, truncated, or allocation-exceeding files.

These refusals are typed and include the operation, interleave, or feature that
put the file outside the cohort. FLI/FLC does not enter scope.

## Playback contract

ANIM is a sequential frame source. Opening it yields metadata and a player at
frame zero. Advancing yields the next indexed frame, palette, duration, and
display information; the Play198x boundary converts that frame to RGBA for a
shell.

The first slice supports restart, pause/resume, and sequential advance. It does
not promise arbitrary seeking. Restart reconstructs from the initial frame;
future seeking may replay from the start or add bounded checkpoints after real
consumer needs establish which trade-off is useful. The public contract must
not imply that every frame is materialised.

A `reltime` of `0` gives the frame a duration of one jiffy: the specification
times each frame from the vertical blank after the previous one, so the next
vertical blank is the shortest valid interval. FFmpeg plays these files at the
same rate. The metadata also reports that the file does not specify its own
speed. In the measured files the speed was set outside the file, by the
player's command line (ShowANIM's `+#`, "force timing of # jiffies"). So a
caller may supply a forced frame duration that replaces every `reltime`, and a
shell should offer one for files that do not specify their speed.

End of stream stops on the final frame. Looping is a shell choice and restarts
the decoder; the file is not presumed to loop merely because old players often
did.

## State and memory

Operation 5 with default interleave applies each delta to the frame two places
back. The decoder therefore holds two indexed/planar reconstruction buffers
and swaps between them. It produces one RGBA presentation buffer on demand.
It never retains all decoded frames.

At 320×256 with eight planes, two planar buffers plus one RGBA frame are about
480 KiB. The core adds an animation-specific pixel cap of 1,048,576 pixels:
at eight planes the same working set is about 6 MiB, excluding the caller-owned
input. Declared dimensions, row sizes, chunk sizes, frame counts, and all
products and offsets use checked arithmetic before allocation or slicing.

The browser currently receives the complete input as bytes, so its shell must
also reject an animation above a documented input-size limit before copying it
into wasm. The implementation plan measures the existing transfer path and
sets that number; this contract does not invent it in advance.

## Reuse boundary

The current ILBM crate returns chunky indexed pixels. ANIM5 deltas operate on
planar byte-columns, so its returned `Ilbm` is useful for metadata and rendered
semantics but is not a reconstruction buffer. Implementation must extract a
small, tested planar BODY seam from the ILBM crate or add an equivalently
bounded internal representation; converting every delta through RGBA would be
both incorrect and wasteful.

The planar seam is `format198x-commodore-amiga-ilbm` 0.1.3's
`decode_planar`, which returns the bitplanes plane by plane, with
`Planar::plane_mut` for applying deltas and `Planar::write_chunky` for
converting a frame into a reused buffer.

HAM6 and Extra Half-Brite frames are rendered, chosen by the CAMG `HAM`
(`0x800`) and `EXTRA_HALFBRITE` (`0x80`) bits. The conversion belongs to the
shared ILBM-to-RGBA presentation, not to ANIM, so still pictures in those modes
are rendered by the same code. FFmpeg decodes both modes, so the differential
gate covers them.

ADF, ZIP, and PowerPacker reuse is genuine: they already deliver entry bytes
to probing and decoding. Existing ILBM palette, aspect, and RGBA conventions
remain the presentation authority. No machine, chipset, or CPU emulation is
involved.

## Correctness gates

- constructed fixtures cover operation-5 literal, repeat, skip, unchanged
  plane, padding, palette change, timing including `reltime` 0 and a forced
  duration, a frame with non-zero pad bytes and junk `interleave`/`bits`,
  HAM6 and EHB frames, and every typed refusal;
- all decoded frames of the three measured files, and of at least one file
  with uninitialised headers, match FFmpeg frame hashes after normalising
  pixel format;
- an ignored local-corpus sweep reports accepted/refused/corrupt counts and a
  histogram of operation, interleave, bits, dimensions, and frame counts;
- truncation and hostile-size tests prove bounded failure without panic;
- native and `wasm32-unknown-unknown` builds pass before a web API is added.

No third-party media is committed.

## Measured cohort

Measured on 2026-11-30 over the local TOSEC Amiga "Animations and Videos"
collection — 1,119 ZIPs and 1,048 ADFs — through `play198x-core`'s container
layer. The sweep is `tests/anim_corpus.rs` in `play198x/play198x`; full
figures are on [#58](https://github.com/play198x/play198x/issues/58).

| Shape | Files |
|---|---:|
| Operation 5, interleave 0, bits 0 | 882 |
| Operation 5 with non-zero pad bytes and junk interleave/bits | 94 |
| Operation 5, interleave 1 (236 XOR brushes, 9 store) | 245 |
| Operation 74 | 100 |
| Operation 3 | 49 |
| Operations 108 and 7 | 3 |
| Corrupt | 18 |

The three amendments above rest on these findings:

- **Frames with `reltime` 0.** 273 files give every frame a `reltime` of 0;
  the specification does not define the value. One, `Lotus.anim` on
  *AGAtron Animation #01*, has 0 on all 99 frames, and its disk plays it with
  `showanim -l +3 anim/lotus.anim` — 20 frames per second, set on the command
  line.
- **HAM and EHB.** 82 accepted files are HAM and 33 are EHB, all identified by
  their CAMG bits. The ILBM path indexed straight into the CMAP and failed on
  them, and on still pictures in those modes.
- **Uninitialised headers.** In every frame with an impossible `interleave`
  (27–255) or `bits` value, the pad bytes are non-zero too; in all 245 genuine
  interleave-1 brushes, they are zero. `Lotus.anim` carries interleave 149 and
  bits `0x950a` on every frame. FFmpeg never reads `interleave`, switches
  operation 5 to XOR only when `bits` is exactly 2, and otherwise swaps two
  buffers; its frames after 98 such deltas are clean. The specification says
  players "should check undefined bits … to assure they are zero", but the
  specification's authors' own player plays the file. The files win.

With these, the accepted cohort is 976 of 1,391 files.

## Reopening the boundary

Another operation or interleave enters scope only with a measured local
cohort, primary documentation, an independent validation path, and a separate
decision about its extra state. Popularity by recollection or decoder
completeness on its own is not enough.
