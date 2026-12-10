# Play198x docs

> Read [`PRINCIPLES.md`](PRINCIPLES.md) first. [`MANIFESTO.md`](MANIFESTO.md) is why the project exists.

Documentation repo for Play198x. Part of the `play198x` org container; see
[`../AGENTS.md`](../AGENTS.md) for the org layout and the 198x family's shared project context (private; not part of this repository)
for the 198x family as a whole.

Play198x is **building**. The data-driven core is designed in
[`specs/`](specs/), planned in [`plans/`](plans/), and implemented — it probes a
file, decodes the four image formats to RGBA, plays a ProTracker module, and
plays ZX Spectrum `.ay` and ROM-free callable PSID tunes behind separate
optional features. Their own Z80 or 6502 code runs against Emu198x's published
CPU and sound-chip crates on deliberately small hosts; neither ships a ROM.
RSID and zero-play-address PSID belong to Emu198x because they require a
continuously scheduled C64 machine. ROM-dependent and multi-SID tunes are
identified and explicitly declined.
`play198x-core` is published on crates.io. Read the specs before proposing
changes to scope or architecture.

## Not here

- The binding decision and boundaries — the 198x family's decision *Play198x is a sibling — the retro media player/viewer (audio, image, animation)* (private; not part of this repository).
- Whole-machine emulation and the chip cores Play198x reuses — Emu198x.
- Hardware facts — held in the project's private reference library, which is never cited by path; cite the published source by name (title, publisher or author, year, page or section).
