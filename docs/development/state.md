# svara — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures
> (durable); this file is **state** (volatile).

## Version

**3.15.2** (2026-12-31) — **sentences in the memory of the caller.** Whatever makes an object has a form
that takes an Allocator, `..._a(al, ...)`, and an object takes from it what it needs later (ADR-0021).
kiran asked for it: a program that has started a thread can't lead `alloc` elsewhere any more, and each
sentence left 395 kB behind. No sample changes. Until the pin of naad moves to 2.3.9 svara builds naad's
noise generator, LFO and biquad itself. What renders without a context, trajectories, contours, spectra and
saving still take `alloc`.
**2,873 assertions / 31 suites**, `cyrius audit` exit 0.

**3.15.1** (2026-12-30) — **the pitch that was asked for, and one sound at a time.** Three findings
of kiran's. The vibrato stood still at its lowest, 3 to 5 % below every voice (ADR-0018); a diphthong
on a context took seven times as long as a vowel (ADR-0019); and a refused allocation ended the
process (ADR-0020). `svara_stream_new` and `svara_stream_next` make one sound for each call and
allocate nothing after the first. The sound changes in every voice with a vibrato and in every
diphthong on a context; with the vibrato's rate at 0 everything else is 3.15.0's, bit for bit:
3,212,911 values of all render paths, on x86_64 and on aarch64. Released as a patch, as the maintainer asked.
What kiran found on the roadmap's first two items stands in its issue, which stays open for them.
**1,761 assertions / 30 suites**, `cyrius audit` exit 0.

**3.15.0** (2026-12-24) — **a context to use again, a stream to stop, and cyrius 6.7.24.**
`svara_synthctx_reset` makes a used context as new and `svara_sequence_stream` renders at a speed
for a sink that can end it, both asked for by hoosh; `svara_phoneme_event_new_a` is shabda's. The
scratch that the spectral functions and the prosody contour keep in globals comes from the freelist:
taken from `alloc`, it could lie in an arena that the caller took back. A sample vec keeps exactly
its samples, 8 bytes each (`vec_from_buf`). Of 558,719 sweep values, 3,661 magnitudes of
`svara_spectral_analyze` moved in the last bits with hisab 3.6.0, on x86_64 and on aarch64. On
x86_64 every sample of every render is the same bits. On aarch64 7,072 audio samples moved, by at
most 8.1e-15 of the largest in their section: `f64_exp` is another algorithm there since cyrius
6.7.21. The toolchain and naad 2.3.6 take the hot paths to about half of 3.14.0's instructions on
x86_64. The consumer floor is cyrius 6.7.23.
**1,642 assertions / 29 suites**, `cyrius audit` exit 0.

**3.14.0** (2026-11-16) — **one plosive and one trill, and the quirks lane closed.** The last
3.9.x item, decided by the maintainer in ADR-0017. The context path (the stream, pool, batch
render and `svara_synthctx_synthesize`) used fixed thirds and no aspiration for plosives, and an
approximant for trills, as the Rust's context path does. Both paths now use the free path's:
per-plosive voice-onset timing with aspiration on /p t k/ (`svara_ph_plosive_run`, reading
`svara_vot_for_plosive_into` from the stack), and a trill modulated at 15 to 25 Hz
(`svara_ph_trill_run`). Only the context path moved; the free path is the same bits. With it the
3.9.x lane closed, from 3.9.0 to 3.14.0, ADR-0012 to ADR-0017. **1,445 assertions / 27
suites**, `cyrius audit` exit 0.

**3.13.0** (2026-11-16) — **tone in every render.** The fifth 3.9.x quirk, decided by the
maintainer in ADR-0016. An event's tone was voiced only by `render_planned`, as in the Rust;
`sequence_render`, the stream and the batch render gave the same samples with or without it.
The glottal source can now carry a tone (`svara_glottal_set_tone`) and look its contour up at
each period start, where `render_planned`'s per-sample f0 takes effect, which gives the same
pitch track. The tone ids, a non-allocating points table and the contour lookup moved to
`glottal.cyr`. Untoned output is bit-identical; only the sweep's toned sequence moved. One
3.9.x item is left, the plosive and trill path differences. **1,441 assertions / 27 suites**,
`cyrius audit` exit 0.

**3.12.0** (2026-11-16) — **formants that move keep ringing.** The fourth 3.9.x item, decided
by the maintainer in ADR-0015. Every retarget of the formant bank also reset it, as the Rust's
does. So `render_planned`, which retargets every sample, produced no formants (/a/, /i/ and /u/
had the same spectrum), the context's diphthong had none either, and the free diphthong was
mostly 64-sample reset transients. `svara_tract_retarget` now keeps the resonators' state, and the
four loops that retarget as they go use it. `render_planned`'s vowels carry their formants, both
diphthong paths glide at about −53 dB, and `render_planned` costs 0.937x the instructions.
**1,424 assertions / 27 suites**, `cyrius audit` exit 0.

**3.11.0** (2026-11-16) — **the Rosenberg pulse closes.** The third 3.9.x quirk, decided
by the maintainer in ADR-0014. The default glottal pulse had only Rosenberg B's opening phase
and closed at once, as the Rust's does, so `set_speed_quotient` did nothing. It is now the full
two-phase Rosenberg B, with SQ = Tp / Tn. A gain of +17.06 dB keeps a default /a/ at 3.10.0's
RMS, chosen when the unnormalized pulse put /a/ under the Rust's 0.001 audibility bar. Timbre is
darker everywhere. /i/ is 7.5 dB louder and /aɪ/ 17.9 dB, the latter through the diphthong
path's bank rebuilds, the 3.9.x glide item. A NaN speed quotient is refused. Effort voices (LF)
are unchanged. **1,411 assertions / 27 suites**, `cyrius audit` exit 0.

**3.10.0** (2026-11-16) — **every vowel carries its tilt.** The second 3.9.x quirk,
decided by the maintainer in ADR-0013. The per-vowel spectral tilt, which the Rust computes
and drops, is applied in every path: the free synths, the context, and `render_planned`
per event. It is converted from dB/octave to the filter's TL over 3.32 octaves
(`svara_phoneme_tilt_tl`). /a/ loses 4.6 dB overall and 5.7 dB above 2 kHz; /i/ loses 0.4
dB. Every vowel-bearing sweep section moved (223,451 values), and nothing else.
`tests/synthpaths.tcyr` holds each path to 3.9.0's code plus the one tilt line. **1,402
assertions / 27 suites**, `cyrius audit` exit 0.

**3.9.0** (2026-11-16) — **the glottal tilt reads its units.** The first 3.9.x quirk,
decided by the maintainer and recorded in ADR-0012. `svara_glottal_set_spectral_tilt` was
documented as dB/octave but read the value as a low-pass corner in hertz, the Rust's formula,
so any tilt above 0 muted the voice by about 33 dB. Normal effort came out 26 dB below
loud. The tilt is now Klatt's TL (dB down at 3 kHz), with the coefficient memoized per
change. Soft, normal and loud come out at −61.0, −60.4 and −60.0 dB. Whisper keeps the
Rust's integrator, and the per-vowel tilt stays unapplied, for a decision of its own. In the
sweep, only hostile entry 50 moved. **1,391 assertions / 27 suites**, `cyrius audit` exit 0.

**3.8.8** (2026-11-16) — **the performance lane closed.** `svara_seq_crossfade` stays
public in `src/`: hoosh's suite calls it as the reference for its own streamed crossfade.
`docs/benchmarks.md`'s table is now measured across the lane, 3.8.2's benches run in turn
with 3.8.8's. The full chain went from 184 to 154 µs per 1,024 samples, about 150x real
time, and a 10-phoneme sequence render from 5.04 to 3.81 ms. The roadmap's 3.8.x section is
gone, and its method notes are in `benchmarks.md`. `src/` differs from 3.8.7 only in a
comment. **1,376 assertions / 27 suites**, `cyrius audit` exit 0.

**3.8.7** (2026-11-16) — **the per-class synthesis written once.** The free path's
`svara_ph_synth_*` and the context's `svara_synthctx_*` repeated each other. Every run
the two write the same way is now one `svara_ph_*_run` they both call: fricative,
affricate, click, ejective and implosive, the burst and voiced runs, the nasal place
and the approximant's breathiness and gain. What the Rust's two paths do differently,
the plosive's timing and the trill, stays apart for 3.9.x. Every value is the same bits.
No suite pinned a consonant's samples, and twelve mutants of the runs passed them all,
so a new one, `tests/synthpaths.tcyr`, holds both paths to 3.8.6's code bit for bit.
**1,376 assertions / 27 suites**, `cyrius audit` exit 0.

**3.8.6** (2026-11-16) — **two roadmap items closed by measurement, and one `approx`.**
`src/` is unchanged from 3.8.5.
- **naad's block forms don't fit the tract.** Its feedback ties every stage to the last
  output, and noise drawn ahead would break the glottal save / restore. The cost a block
  form would save sits in naad's per-sample biquad and noise, and lean versions of those
  two took svara's chain to 0.947x its instructions, bit-identical. That is now a naad
  issue, and the item is blocked on it.
- **Per-phoneme glottal source and tract stay.** They measured 0.43% of a phoneme's
  instructions and under a byte a sample, so they are not worth a second constructor.
- **One `approx`.** The thirteen suites that each defined it share
  `tests/approx.cyr`.

**1,370 assertions / 26 suites**, `cyrius audit` exit 0.

**3.8.5** (2026-11-16) — **the per-sample path without derived accessors.** The 84
accessor uses left on the per-sample path, glottal source to DC blocker, read and write
at `const` offsets declared beside each struct, which keeps its derived accessors for
everything else. A test per struct pins each offset to its field. Against 3.8.4 the
chain (`synthesize_into`) retires 0.952x the instructions in 0.924x the cycles, a phoneme
0.956x in 0.929x; `render_planned`, whose cost is its retargeting, 0.992x. Every value
is the same bits. The mutation run found that nothing held jitter and shimmer apart,
and a new group does. **1,370 assertions / 26 suites**, `cyrius audit` exit 0.

**3.8.4** (2026-11-16) — **the formant bank, one record per slot.** The bank kept its
eight slots as the Rust's structure of arrays, seven parallel buffers. Each slot is now
one 56-byte record, read and written at `const` offsets, and a slot's coefficients are
computed straight into it. Derived accessors were tried first and cost 5.4% more
instructions than 3.8.3: on cyrius 6.7.18 each keeps a jump, and a getter costs 2
instructions more than a `load64`, a setter 6 more than a `store64`. At `const` offsets the
formant filter retires 0.951x of 3.8.3's instructions in 0.897x the cycles, the tract
0.970x in 0.895x, `render_planned` 0.965x in 0.948x. Every value is the same bits. A
bank keeps 1,016 bytes instead of 1,104. The accessor cost is filed upstream. **1,352
assertions / 26 suites**, `cyrius audit` exit 0.

**3.8.3** (2026-11-16) — **each render keeps its samples about once.** A cyrius vec
cannot be sized up front, and doubling from 16 slots in an arena that never frees kept
every render's output about four times over. `svara_vec_adopt` hands the vec the buffer
the samples were rendered into, through an Allocator of svara's own. `sequence_render`
crossfades straight into one presized output, and the batch renders size theirs from the
plan. Each render keeps 0.30x to 0.50x of 3.8.2's bytes: `sequence_render` 24 bytes a
sample instead of 81, `render_planned` 10 instead of 27. Every value is the same bits.
`vec_with_capacity` is asked for upstream. **1,342 assertions / 26 suites**, `cyrius
audit` exit 0.

**3.8.2** (2026-11-16) — **the tract chain in 0.74x the instructions.** The formant bank
skips its unused slots while that is exact, the tract keeps its quality flags as bits,
a converged smoother returns at once, and cyrius inlines the formant filter's wrapper.
`tract process_sample` retires 0.744x of 3.8.1's instructions in 0.709x the cycles, and
the full chain is ≈ 0.18 µs a sample, about 125x real time. Every value is the same
bits. Benches now cover the four Rust scenarios that had none. **1,303 assertions / 26
suites**, `cyrius audit` exit 0.

**3.8.1** (2026-11-16) — **`render_planned` in 0.84x the instructions.** A component
profile put 57% of the loop in the per-sample bank rebuild's `cos`, `sin` and `sinh`.
The bank now memoizes each slot's trig on its exact keys. The tract writes a validated
target straight into its record, per-event values are computed once per event, the
nasal notch is not retuned to its own place, and tone contours are filled once per
event. `render_planned` retires 0.845x of 3.8.0's instructions and the toned render
0.840x, both in about 0.80x the cycles; every value is the same bits. **1,297
assertions / 26 suites**, `cyrius audit` exit 0.

**3.8.0** (2026-11-16) — **a streaming sequence render.** `svara_sequence_render_into`
renders a sequence on the caller's context and passes each sample to a sink as soon as
no later crossfade can change it. The plan is `svara_sequence_render`'s, and on a context
that has already streamed the same sequence it allocates nothing. It holds back the longest fade-in in the plan, because one
can reach back past the previous phoneme. hoosh's issue is resolved, so no filed issue is
open. No existing output moves. **1,286 assertions / 26 suites**, `cyrius audit` exit 0.

**3.7.0** (2026-11-16) — **`rust-old/` is retired, and its bar kept**
([ADR-0011](../adr/0011-retire-rust-old-keep-its-bar.md)). The 36 tracked files and
445 MB of build output are gone. The Rust stays readable at tag `3.6.5`, the last that
carries it, and rebuilds from there: 165 unit, 45 integration and 3 doc tests pass. No
`src/` change: `build/svara` is byte-identical and `dist/svara.cyr` differs only in its
version line. The live instructions now point at the tag. **1,239 assertions / 25
suites**, `cyrius audit` exit 0.

**3.6.5** (2026-11-16) — **the Rust tests left unported, and the three filed issues.**
Every Rust `#[test]` was mapped onto the suites: 4 had no Cyrius assertion and 21 a
weaker one, and all 25 are now ported from the Rust, with no defect found. Concurrent
renders that share no object are safe (module scratch moved into objects or onto the
stack, or locked), a bandwidth whose coefficients overflow is refused
([ADR-0010](../adr/0010-refuse-a-bandwidth-whose-coefficients-overflow.md)), and a
warmed context allocates nothing per phoneme. Audio and JSON are unchanged across
558,721 values; seven hostile cases now refuse. **1,239 assertions / 25 suites**,
`cyrius audit` exit 0.

**3.6.4** (2026-11-16) — **each dep's newest tag.** hisab 3.5.0, naad 2.3.5, goonj
2.3.2; sakshi 2.5.10 is now a stdlib leaf, declared in `[deps].stdlib`. cyrius stays
6.7.18, and the consumer floor stays 6.7.2, re-measured. No API change, and audio,
JSON and hostile-input results are identical to 3.6.3 across 558,721 values and 638
cases. ⭐ naad 2.3.4 made three constructors return `NAAD_ERR_ALLOCATION` where they
used to stop inside naad, and `svara_glottal_new` kept two of those results as
handles: a refused noise allocation then faulted at `0xfffffffffffffffa` on the first
sample. It now returns `SVARA_ERR_COMPUTATION`, pinned by the new
`tests/allocrefused.tcyr`. **1,150 assertions / 24 suites**, `cyrius audit` exit 0.

**3.6.3** (2026-11-07) — **the P(-1) sweep.** The first audit since 3.1.3 and the
first against the compiled oracle: six cluster audits, a real fuzz target, fault
injection, an all-zero sweep, coverage and an independent review. 39 findings: 30
repaired (1 P0, 4 P1, 13 P2, 12 P3), each with a test that fails without it, 8
recorded in [ADR-0009](../adr/0009-what-the-3-6-3-audit-leaves-open.md), 1 upstream
(the cyrius derive decoder hangs on a stray `}` in a vec of structs; `svara_validate_json` guards it). Report: [`docs/audit/2026-11-07-audit.md`](../audit/2026-11-07-audit.md).
Audio on valid input is unchanged across 558,721 values. Context, pool and batch
states gain `glottal` and `tract` fields, and 3.6.2 documents still restore.
**1,127 assertions / 23 suites**, `cyrius audit` exit 0.

**3.6.2** (2026-11-07) — **the roadmap holds only what is left.** No code change:
every `src/` edit is a comment, and `build/svara` is byte-identical to 3.6.1. The
f32 P0 is closed ([ADR-0008](../adr/0008-the-synthesis-core-stays-f64.md)), the
consumer gate is re-measured (dhvani passes 65 of 65 suites against svara 3.6.1 on
the current stack), test builds are warning-free, and `scripts/sweep/` keeps the
old-against-new harness. ⚠ `tests/svara.fcyr` turned out to be the scaffold stub, so
`cyrius fuzz` proves nothing until 3.6.3. **941 assertions / 22 suites**,
`cyrius audit` exit 0.

**3.6.1** (2026-11-07) — **cyrius 6.7.18 and each dep's newest tag.** hisab 3.4.1,
goonj 2.3.1, naad 2.3.3, sakshi 2.5.10 (transitive). No API or `src/` change, the
consumer floor stays 6.7.2, and audio, JSON and hostile-input results are identical
to 3.6.0. ⭐ hisab 3.4.1 moved its scratch to the stack, so a toned render falls from
115 to 35 bytes per sample, the same as an untoned one. **939 assertions / 22
suites**, `cyrius audit` exit 0.

**3.6.0** (2026-11-07) — **cyrius 6.7.9 and its matched dep set.** hisab 3.4.0,
goonj 2.1.0, naad 2.3.0, sakshi 2.5.8 (transitive). It is a minor because the
consumer floor moves: **consumers now need cyrius 6.7.2 or later**, measured with a
from-scratch consumer. No API change, and synthesis output is bit-identical to 3.5.6
across 556,096 values. ⭐ hisab retired `calc_monotone_cubic`, which svara called, and
moving to the checked form fixed a parity bug: `svara_prosody_f0_at` read a contour
at exactly 0.0 as 1.0. **937 assertions / 22 suites**, `cyrius audit` exit 0.

**3.5.6** (2026-11-07) — **cyrius 6.6.20 and its matched dep set.** hisab 3.3.7,
goonj 2.0.6, naad 2.2.5, sakshi 2.5.7 (transitive). No API change. `num_fft` moved
to `Result`, the one hisab call that needed it; 91 fns gained the doc comment
cyrdoc no longer takes `#must_use` for; `cyrius.lock` and `lib/` regenerated from
clean. ⭐ naad and goonj each found aborts their suites stayed green over at this
same step, so svara was checked directly: 616 hostile cases and 556,096 values, old
tree against new. Nothing changed but rounding, at most 4.3e-14 of peak.
**927 assertions / 22 suites**, `cyrius audit` exit 0.

**3.5.5** (2026-09-12) — **cyrius 6.6.3.** 6.6.2 could not compile the project: its
declaration scan stopped at the first `#inline`. naad moved to 2.2.4, and svara's
12 `#inline` markers that never inlined were removed.

**3.5.4** (2026-08-31) — **two memory-safety repairs, same family:** a
dependency's return value believed rather than checked. Together they meant
**every sample rate in (1000, 7500] aborted the process** — `svara_tract_new`
reported success and handed back a tract that could not survive its own next
call. (1) The five-formant write into a one-formant fallback bank, below.
(2) `svara_tract_new` stored two unchecked naad error codes as filter pointers:
its fixed 250 Hz notch needs a rate above 500 and its 600 Hz subglottal bandpass
above 1200, and below those a negative code became the filter. Both now report.
The band above 1200 Hz, which never worked, now renders. **927 assertions /
22 suites**, `cyrius audit` exit 0. No API change.

<details><summary>the first repair in detail</summary>

**3.5.4** (2026-08-31) — **one memory-safety repair.** ⭐ A tract built at any
sample rate in **(1000, 7500]** aborted the process on its next
`set_formants_from_target` call. Every vowel target carries F5 = 3750 Hz, so
below nyquist-for-F5 `svara_tract_new` fell back to its documented single 500 Hz
formant and stored that **one-element** vec as the tract's record — while
returning the tract as **valid**. `svara_vowel_target_to_formants_into` then
wrote five formants into one slot: `"vec: index out of bounds"`, with no code a
caller could check. Now returns `SVARA_ERR_INVALID_FORMANT` and leaves the
fallback bank usable. **Found by prani**, whose entire public synthesis surface
aborted in that band.

</details>

**3.5.3** (2026-08-26) — **documentation sweep.** ⭐ The headline performance
figure had been wrong since 3.0.0 and understated svara: every doc said
"0.56 µs/sample, ~40× real-time", summed from glottal + formant + tract — but
**`tract process_sample` already contains the formant bank**, so that
double-counts it. Measured end to end by `tract synthesize_into`, the chain is
**0.35 µs/sample, ~64× real-time** (and glottal + tract agrees to 0.5 ns).
`SECURITY.md` still listed "1.x: Yes" while 3.0.0–3.1.2 carry five reachable
defects; rewritten per-release with reproducers. Roadmap made future-facing with
`rust-old/` **parked on dhvani**. Counts re-derived from the tree; every relative
Markdown link verified.

**3.5.2** (2026-08-26) — **the oracle's preserve-first gate.** Everything retiring
`rust-old/` needs before it can go, except consumer-green: five
runnable `examples/` ported from `rust-old/examples/` (svara had **none**, and CI
now builds and runs them); the third v2.0.1 quirk annotated in code (`tone` is
honoured only by `render_planned`) where it had been described only here; the
recovery incantation `git show <tag>:rust-old/…` recorded in ADR-0001 and
CONTRIBUTING **and verified** against every tag; and the last NaN hole closed —
[ADR-0007](../adr/0007-reject-nan-formant-parameters.md) rejects NaN formant
parameters, a **deliberate divergence**, since the oracle accepts them and emits
a whole buffer of NaN having returned `Ok`. That was the last exception to
ADR-0001's own "reject NaN positively" rule. 917 assertions.

**3.5.1** (2026-08-26) — **the five oracle test gaps.** `tests/oracle.tcyr`,
69 assertions, every expected value re-derived from `rust-old/` and cited by
line. ⭐ **`svara_tract_set_quality` appeared in no suite or bench**, so every
quality-conditional branch ran Full-only under test. Also closed: jitter/shimmer
non-periodicity, `set_breathiness`, spectral energy at F1 on *synthesized*
speech, and seven bridge maps tested on neither side. **No defects found.**
Separately: **`cyrius audit` prints `scope: src` and never lints `tests/` or
`benches/`** — a new suite had five >120-char lines and audit still said clean.
CI lints them now.

**3.5.0** (2026-08-26) — **the redundant input delay line.** All eight biquads
in the formant bank are driven by the same input, so `x1`/`x2` held identical
values in every slot — 16 bytes of state doing the work of 2, and 32 memory ops
per sample doing the work of 3. **Measured before changing anything:** 28,672
cross-slot comparisons over 4,096 samples of real signal found **zero**
divergence, with `y1` (genuinely per-slot) differing as the control. Now two
scalars: **−6.0%** formant `process_sample`, **−4.2%** `process_block`, **−2.4%**
tract `process_sample`, **bit-identical** output, 128 fewer bytes per bank.
Roughly what the reverted AVX2 prototype bought, with no toolchain dependency.
Also: the roadmap's *"hoist coefficient recompute out of the tract per-sample
loop"* had nothing to hoist (corrected), and a `#inline` experiment on the four
per-sample quality predicates measured **+0.7%** and was reverted with the
negative result recorded in `src/lod.cyr`.

**3.4.0** (2026-08-26) — **structured logging (M-log).** svara emitted no
diagnostics at all; it now routes tracing through **sakshi**, off by default
behind `-D LOGGING` and **compiled out entirely** when off — no log call, no
runtime level check, no call frame. Four coarse entry points instrumented
(sequence render, batch render, synthesis-context render, pool render);
**never per-sample**, asserted structurally by `scripts/check-logging.sh`.
Spans are **token-based** — `svara_span_leave(token)` unwinds to a recorded
depth — because every instrumented entry point has early returns and a plain
enter/exit pair would leak a span on each, against a 16-deep stack. Two
gotchas found and handled: **sakshi does not level-gate span events** (so
`SVARA_LOG=off` would otherwise still stream ENTER/EXIT), and **`cyrius test`
does not forward `-D`** (so `cyrius audit` only ever compiles the OFF half —
hence the script, wired into CI). 840 assertions / 21 suites, plus 58 that
exist only in the logging build.

**3.3.2** (2026-08-26) — **glottal restore is exact.** 3.3.0 documented a
limitation that was not real: naad derives `#derive(accessors)` on
`NoiseGenerator` and `Lfo`, and svara links against its bundle in one flat
namespace, so the PRNG cells and LFO phase were reachable all along.
`SvGlottalState` carries them now and the test asserts **identity** with
breathiness and vibrato on, where it used to assert divergence. No naad change
was needed. 828 assertions.

**3.3.1** (2026-08-26) — **docs, CI, stale claims.** No source change. The
finding with consequences: **CI ran four steps and none of the gate it
documents** — install, deps, build, `cyrius test`, while `CONTRIBUTING.md` names
`cyrius audit` as the pre-PR gate and this file documents eight. It now runs
audit + fuzz + deny, asserts the toolchain matches the pin before `cyrius deps`,
and fails if `dist/` is stale. Four Rust-era docs rewritten (`threat-model.md`
asserted parameter-validation mitigations that 3.1.3 disproved, and is the v1.0
audit's prerequisite); the four pre-port ADRs re-homed to `docs/adr/` as
**0003–0006**; `.gitignore`'s Rust-era `*.csv` retired so `benches/history.csv`
is trackable; `CLAUDE.md`'s mission statement written.

**3.3.0** (2026-08-26) — **state companions.** The nine engine types ADR-0002
excluded from direct derive each got a flat companion the derive *can* reach plus
`save`/`restore`: `SvGlottalState`, `SvVocalTractState`, `SvKeypointState`,
`SvTrajectoryState`, `SvSynthCtxState`, `SvSynthesisPoolState`,
`SvBatchRendererState`, `SvRenderOutputState` (and `SvSpectrum`, which was
already flat and only needed annotations). Derived types **13 → 22**, suite
**745 → 826**. Restore is measured behaviourally, and its **two limits are pinned
by tests that assert the divergence exists**: naad's `NoiseGenerator` cell and
`Lfo` phase cannot be read out, and filter delay lines are not state (Rust
discards them on every `set_formants` too). The tract now records its own
`formants` and `nasal_place` — both were previously thrown away, and a fresh
tract misreported its formants until a control assertion caught it.

**3.2.0** (2026-08-26) — **container serde.** Serialized surface 8 → **13**
types: `SvSmoothedParam`, `SvRng`, `SvF0Point` (new — the raw 16-byte
`(time, value)` pair given a type), `SvProsodyContour` (`Vec<SvF0Point>`),
`SvPhonemeSequence` (`Vec<SvPhonemeEvent>`). Round-trips are asserted
**behaviourally**: a restored `Rng` reproduces 32 draws exactly, a restored
contour traces the same curve at 21 points, a restored sequence renders
**bit-identical audio**. Two premises of M2 turned out false and are corrected in
[ADR-0002](../adr/0002-serialization-boundary.md) — the Rust had **zero
`#[serde(skip)]`** to inherit, and the toolchain **cannot decode a nested
`#derive`-struct field** in either direction, which rules out 6 of the 9 types
M2 named. `SvProsodyContour`'s scratch moved to module level (a serialized struct
may not hold a raw pointer — no skip attribute exists). 745 assertions / 20
suites; every render path still bit-for-bit identical to 3.1.2.

**3.1.3** (2026-08-26) — **P1 audit sweep.** Five defects reachable through the
public API with no unsafe usage by the caller, all confirmed by running them
rather than reasoned about: a **SIGSEGV** (`alloc` returns 0 on failure and svara
wrote through it — `synthesize(vowel, 44100, 6100 s)` was the reproducer), three
**process aborts** (a negative spectrum bin reaching `vec_get`, from `f64_to`
emitting INT64_MIN where Rust's `as usize` saturates), a **silent NaN** (an
inverted range test accepted a NaN f0 that Rust rejects), a constructor that
returned an error code *as a pointer*, and an **infinite loop** in `next_pow2`.
Plus the per-sample allocation in `render_planned`: **1,121 → 33 bytes/sample**
untoned, **1,505 → 113** toned, into an arena that never frees. Output is
**bit-for-bit identical** across ten render paths. 634 → **713 assertions** / 20
suites. See [ADR-0001](../adr/0001-signed-index-and-float-conversion-hazards.md).

**3.1.2** (2026-08-26) — toolchain + dependency catch-up. Cyrius pin
**6.4.13 → 6.5.35** (109 releases), and every dependency to its current tag:
hisab **2.6.7 → 2.11.2**, naad **2.1.1 → 2.2.1**, goonj **2.0.0 → 2.0.4**,
sakshi **2.4.2 → 2.4.11** (transitive). One breaking upstream rename absorbed —
naad 2.2.0's `FILTER_* → NAAD_FILTER_*`, which `src/tract.cyr` uses in two
places (nasal antiformant, subglottal bandpass); values unchanged, so it is a
compile-time break only. 90 lines reindented by the fixed `cyrfmt` (6.5.28
taught it to track parentheses). 634 assertions / 18 suites green, benchmarks
within noise of 3.1.0, and **`cyrius audit` now exits 0** (see Quality gate).

**3.1.1** (2026-08-26) — pin-only: Cyrius `6.4.12 → 6.4.13`. No source change.
Tagged without a CHANGELOG section at the time; recorded retroactively in 3.1.2.

**3.1.0** (2026-07-06) — synthesis performance. `svara_ph_synth_diphthong`
re-solved the whole formant biquad bank on *every* sample of a glide; it now
recomputes at a control rate of 64 samples and holds the coefficients between
updates. Diphthong render **5.42 ms → 0.94 ms (~5.8×)**, now faster than the
Rust oracle (1.09 ms), which still re-solves per sample. Perceptually identical;
the tolerance suite passes unchanged. SIMD (`f64v4`) on the formant bank was
prototyped and reverted — the loop is memory-bound.

**3.0.1** (2026-07-05) — dependency maintenance: pinned naad **2.1.0 → 2.1.1**
(naad's abaco↔naad namespace de-collision — the two bare dB helpers gained the
`naad_` prefix). svara doesn't call them, so this was a pin-only bump.

**3.0.0** — Rust→Cyrius port complete (shipped 2026-07-03; started 2026-07-03
via `cyrius port`). **Full behavioral parity** with the Rust 2.0.0 surface:
all 19 modules ported, 634 test assertions / 18 suites (vs Rust 213 tests),
11 hot-path benchmarks. 8,785 lines of Rust were kept at `rust-old/` as the
parity oracle until 3.7.0 retired them; tag `3.6.5` still carries them
([ADR-0011](../adr/0011-retire-rust-old-keep-its-bar.md)).

## Toolchain

- **Cyrius pin**: `6.7.24` (in `cyrius.cyml [package].cyrius` — the single
  source of truth; CI reads it and never hardcodes a version)
- **Consumer floor**: cyrius **6.7.23**, measured from `dist/svara.cyr`. It is what
  a consumer needs, and hisab 3.6.0 sets it; svara 3.14.0 needed 6.7.2.
- `lib/` holds 50 stdlib files vendored from `~/.cyrius/versions/6.7.24/lib`
  (sakshi among them since 3.6.4, `thread` with its 8 companions since 3.6.5, for
  `tests/concurrency.tcyr` only, and `freelist` since 3.15.0) plus the 3 dependency
  bundles. `cyrius.lock`: 53 deps locked, 3 commit-pinned.
- **`cyrfmt` canonical continuation indent is 2 spaces per open-paren level**
  (4 also accepted). 6.5.28 fixed the formatter, which had never tracked
  parentheses; the pre-6.5.28 8-space convention is retired.
- **`lib/bench.cyr` measures the timer floor** and subtracts it from every
  sample (6.5.19). It prints the measured value and `bench_clock_overhead_ns()`
  returns it — never write a clock-overhead figure into a comment, it is host
  specific across a ~230× range.

## Port decisions (locked 2026-07-03)

- **Backend**: carry only the `naad-backend` path (reuse Cyrius naad's biquad /
  noise / LFO); drop svara's internal fallback; collapse the tract/glottal CFG split.
- **Static data tables** (phoneme / vowel / formant / duration / tilt): the Rust
  tables are `match`-based *pure functions*, not serde — so they port as **embedded
  Cyrius code** (if-chains, like formant's `from_vowel`), NOT externalized data
  files. (Refined 2026-07-03 after reading phoneme.rs — a synth library shouldn't
  carry a runtime data-file dependency; JSON typed-DOM belongs to the actual serde
  surface.) A `#derive(json)` proposal to erase the serde-codec tedium was
  filed in the cyrius repo: `docs/development/proposals/2026-07-03-derive-json-codec.md`.
- **Parity bar**: tolerance parity — port the 213 Rust tests as `.tcyr` with f64
  within-epsilon assertions + benchmark parity. Transcendentals aren't bit-identical across arches.
- **v2.0.1 quirks**: preserved for parity at the port, all three; decided since, with the
  rest of the 3.9.x lane, in ADR-0012 to ADR-0017 (3.9.0 to 3.14.0).
- **Naming**: every svara symbol is `svara_`/`SVARA_`/`SV_`/`Sv`-prefixed so the
  svara distlib coexists with naad's bundle in one flat namespace.

## Port progress (module by module)

Order: foundation → DSP primitives → excitation/tract → speech-science → orchestration.

| # | Rust module | Cyrius | Status | Tests | Notes |
|---|-------------|--------|--------|-------|-------|
| L0 | error.rs + dsp.rs | src/error.cyr | ✅ ported | 25 | enum→codes; validators + tolerances folded in |
| L0 | rng.rs | src/rng.cyr | ✅ ported | 19 | PCG32, golden-value verified |
| L0 | smooth.rs | src/smooth.cyr | ✅ ported | 8 | one-pole; exp via ganita builtin |
| L0 | math.rs | — | ✅ n/a | — | libm/std shim → maps to ganita/f64 builtins; no module needed |
| L1 | formant.rs | src/formant.cyr | ✅ ported | 41 | svara's own 8× bandpass bank, one record per slot since 3.8.4 (NOT naad); golden coeffs+output verified |
| L1 | spectral.rs | src/spectral.cyr | ✅ ported | 14 | hisab num_fft interleaved-buffer idiom + Neumaier energy |
| L2 | glottal.rs | src/glottal.cyr | ✅ ported | 62 | naad-backend (NoiseGenerator + Lfo); golden Rosenberg + from_rd verified; tilt read as Klatt's TL since 3.9.0 (ADR-0012) |
| L2 | tract.rs | src/tract.cyr | ✅ ported | 48 | naad Notch + BandPass biquads; source-filter feedback; CFG collapsed to naad-backend |
| L4 | lod.rs | src/lod.cyr | ✅ ported | 15 | Quality predicates (pulled early — tract needs it) |
| L3 | phoneme.rs | src/phoneme.cyr | ✅ ported | 299 | FULLY ported: inventory + classification + data tables + free synthesis + SynthesisContext. The crate's largest module (2,636 LOC) |
| L3 | voice.rs | src/voice.cyr | ✅ ported | 36 | VoiceProfile / VocalEffort / EffortParams; presets, builders, formant scaling, effort→glottal |
| L3 | prosody.rs | src/prosody.cyr | ✅ ported | 34 | ProsodyContour (f0 points + monotone-cubic), 4 intonation patterns, 9 tones, stress |
| L3 | trajectory.rs | src/trajectory.cyr | ✅ ported | 12 | TrajectoryPlanner + FormantKeypoint; Catmull-Rom + resistance blend; speaking-rate |
| L3 | sequence.rs | src/sequence.cyr | ✅ ported | 29 | PhonemeEvent/Sequence; coarticulation crossfade render + trajectory-planned render_planned; cluster compression |
| L4 | pool.rs | src/pool.cyr | ✅ ported | 16 | SynthesisPool (pooled SynthesisContext + render_batch + counters) |
| L4 | render.rs | src/render.cyr | ✅ ported | 22 | BatchRenderer / RenderOutput / RenderProgress; progress via callptr |
| L4 | bridge.rs | src/bridge.cyr | ✅ ported | 37 | 19 scalar emotion/TTS/creature/acoustics/weather → synth-param maps |

**ALL 19 Rust modules ported (16 `.cyr` modules; dsp folded into error, math → ganita).
634 assertions passing, all lint-clean.** The full library builds + links; the smoke binary
exercises the entire pipeline (synthesize phoneme, SynthesisContext, sequence render,
pool, batch renderer, bridge maps). The module port is complete.

## Tests

2,873 `.tcyr` assertions across 31 suites: error / rng / smooth / lod / formant /
spectral / glottal / tract / voice / phoneme / prosody / trajectory / sequence /
pool / render / bridge / **serde** / **hardening** / **allocbudget** /
**allocrefused** / **allocator** / **scratch** / **concurrency** / **stream** / **reset** / **pitch** /
**oracle** / **integration** / **synthpaths** / **logging** (+ the `svara.tcyr` smoke) — all passing, all lint-clean. One build warning, on purpose:
`allocrefused.tcyr` redefines `alloc`, and cyrius reports the duplicate. Run one suite: `cyrius test tests/<mod>.tcyr`;
the whole tree recursively: `cyrius test tests`. `tests/logging.tcyr` needs
`./scripts/check-logging.sh` to be exercised with logging ON (57 more
assertions), because `cyrius test` does not forward `-D`.

These are not plain parity ports and exist for reasons worth knowing:

- **`hardening.tcyr` (219)** — adversarial inputs for the hazard class in
  [ADR-0001](../adr/0001-signed-index-and-float-conversion-hazards.md), and since
  3.6.3 one group per sweep repair. Its discrimination is **measured, not
  asserted**: ten public-API probes re-run against a 3.1.2 checkout on the same
  toolchain give **9 failures** (4 wrong value, 3 process abort, 1 SIGSEGV, 1 hang)
  and 1 control that passes on both sides, and every 3.6.3 group was run against
  the code with its fix reverted and failed. Since 3.15.0 it also decodes the documents
  that hung or overread the decoders through cyrius 6.7.18. Re-measure this whenever the group is
  extended — a group where every line flips is a group whose controls are not
  controls.
- **`integration.tcyr` (26)** — the 16 Rust integration tests, 10 of which were
  never ported before 3.6.3.
- **`oracle.tcyr` (120)** — scenarios the Rust asserted and the port asserted
  nowhere or more weakly: five found by auditing `rust-old/`'s tests in 3.5.1, and
  25 more in 3.6.5 when every one of its 210 `#[test]`s was mapped onto the suites. Every expected value is **re-derived from the Rust and cited by line**,
  never taken from running svara. **A suite that ports another suite inherits its
  blind spots** — `svara_tract_set_quality` appeared in no suite or bench at all.
- **`logging.tcyr` (19 off / 76 on)** — the `-D LOGGING` contract. The OFF half
  asserts the six instrumented entry points still behave identically, which is
  what proves the `#ifdef` blocks in their return paths changed nothing.
- **`stream.tcyr` (131, 3.8.0)** — `svara_sequence_render_into`, bit for bit against
  `svara_seq_crossfade` over the segments a second context renders, including a
  fade-in that reaches back past the previous phoneme. Its length is
  `svara_sequence_render`'s, and every up-front refusal comes before any sample.
  Since 3.15.0 also `svara_sequence_stream`: five speeds against a reference that
  divides the plan itself, 1.0 against `svara_sequence_render_into`, the speeds it refuses,
  and a sink that stops it on its first, third or last call. And a sequence that begins
  with an event under one sample, which a new context refused through 3.14.0. Since 3.15.1
  what lies between two calls of a `svara_stream_next`: one sound and one call of the sink
  each, two streams side by side, and what ends one.
- **`pitch.tcyr` (49, 3.15.1)** — the f0 from one period to the next, which no suite looked
  at. Three vibratos against the figures of the Rust's own-phase backend, seven against the
  law at every period start, and the three presets through three render paths by what the
  sound itself shows. On 3.15.0 it fails 26 of its 49.
- **`reset.tcyr` (58, 3.15.0)** — a context that has rendered, then
  `svara_synthctx_reset`, against a new one: every field a render can read, down to
  naad's generators and filters, and then all 101 phonemes in a row. At its own rate,
  at eight rates from 1,201 Hz up, it keeps no bytes. What a new context refuses a reset
  refuses, and it changes nothing.
- **`scratch.tcyr` (28, 3.15.0)** — the scratch svara keeps in globals is not in a
  caller's arena after the arena is taken back, nor on a default heap that is reset;
  growing it gives the outgrown block back, and a refused growth keeps the old one.
- **`concurrency.tcyr` (15, 3.6.5)** — threads that share no object render at once.
  The filed repro (four threads, 4,000 renders), then the tract, glottal, prosody
  and spectral paths hammered from two or four threads, each result compared bit
  for bit with one computed alone. Against 3.6.4's source every check fails, up to
  310,349 mismatches. Needs the stdlib `thread` leaf, declared for it alone.
- **`allocrefused.tcyr` (55, 3.6.4)** — replaces the stdlib `alloc` and refuses requests by
  measured counts, never by written-down indices. It began with what naad allocates for the
  source and the tract, and since 3.15.1 it refuses each request of 66 functions, and of the
  synthesis of all 101 phonemes, alone and with every later one: 10,028 refusals, each of
  which must be an error. A new constructor belongs in its list.
- **`allocator.tcyr` (1,112, 3.15.2)** — every form that takes an Allocator against the one
  without `_a`, out of an Allocator whose bytes arrive full of 0x41: the same samples and the
  same words, nothing taken from `alloc`, and `SVARA_ERR_COMPUTATION` for each request refused,
  alone and with all after it. It says a sentence as kiran does, all of the 101 phonemes among
  them, and then on two threads at once. Its first group holds svara's copies of three of
  naad's constructors to naad's own, word for word; that group goes with the copies when the
  pin of naad moves.
- **`allocbudget.tcyr` (124)** — each `_into` variant compared **bit for bit**
  against the allocating function it replaced (exact `assert_eq` on raw f64
  patterns, not tolerances: same arithmetic, same order, so it holds on every
  arch — unlike a stored golden digest, which transcendentals make
  arch-specific). Plus the marginal-bytes-per-sample budget, each bound paired
  with a control proving the measurement is not reading zero, and since 3.6.5 a
  warmed context's zero bytes per phoneme across every class. Since 3.8.3: a vec
  adopts the buffer its samples were rendered into and never writes past a short one,
  each render's bytes per sample is bounded against its 3.8.2 figure, and each render
  is compared bit for bit with the 3.8.2 code rebuilt from public pieces.

## Benchmarks

18 hot-path benches in `benches/hotpath.bcyr` (auto-discovered by `cyrius bench`),
results in [`../benchmarks.md`](../benchmarks.md), history in `benches/history.csv`
(via `./scripts/bench-history.sh`). Per-sample loops are batch-timed to remove
per-call clock overhead: glottal ~43 ns, formant ~73 ns, tract ~114 ns/sample —
the full glottal → tract chain **≈ 0.15 µs/sample (~150× real-time at 44.1 kHz, 3.8.8)**, measured end to end by `tract synthesize_into` rather than summed — ⚠ `tract process_sample` already contains the formant bank, and summing them double-counted it until 3.5.3. Renders: `/a/`
~368 µs, `/s/` ~133 µs, `/ai/` ~424 µs, 3-phoneme sequence ~1.45 ms,
`render_planned` ~9.75 ms (~12.2 ms toned) (x86_64, 2026-11-16, cyrius 6.7.18,
svara 3.8.8, lowest of three runs interleaved with 3.8.2's). 3.15.0 retires about half of
3.14.0's instructions on those paths (0.48x to 0.54x, and 0.46x to 0.59x of the cycles); it has no
timer table yet. The four Rust benches with no counterpart
until 3.8.2 are in: the tract at Reduced and Minimal quality, a female /a/ and a
10-phoneme sequence.

⚠ **The allocation budget is deliberately NOT benchmarked.** A bump allocation is
a pointer add, so removing 1.1 KB of it per sample moved `render_planned` only
20.6 → 18.6 ms — the cost that mattered was *arena bytes*, which a timer cannot
see. It is pinned in `allocbudget.tcyr` instead. Anything that trades memory for
time in this codebase needs the same treatment.

## Quality gate

All green on the 6.7.24 pin:

| Gate | Command | Result |
|---|---|---|
| fmt | `cyrfmt --check <f>` | clean (49 files) |
| lint | `cyrlint <f>` | 0 warnings, 0 untracked deferrals |
| docs | `cyrdoc --check <f>` | 0 undocumented (425 public fns across 18 modules, plus `tests/` and `benches/`) |
| tests | `cyrius test tests` / bare `cyrius test` | 30/30 suites, 1,761 assertions; the same under `--bounds`, `--aarch64` (qemu) and `--win` (wine) |
| **examples** | `cyrius build examples/*.cyr` + run | 5/5 build and run (CI) |
| **tests/benches lint** | `cyrfmt --check` + `cyrlint` per file | `cyrius audit` walks these now, but its lint leg sums warnings only; this step also fails on untracked deferrals |
| **logging** | `./scripts/check-logging.sh` | builds + passes with AND without `-D LOGGING` (57 more assertions on) |
| **CI** | `.github/workflows/ci.yml` | runs audit · fuzz · deny · pin-check · distlib-current |
| fuzz | `cyrius fuzz` (+ `--poison`, `--bounds`) | 2,400 cases in 15 groups over the public API, 0 failures in each mode; each JSON case also decodes 8 byte-damaged documents that `svara_validate_json` accepts; replay one with `./fz <case>` |
| coverage | `cyrius coverage --exec` | 376/405 fns executed (92%); logging's 16 need `-D LOGGING`, `svara_alloc_refused` exits, and 12 others no suite enters |
| deny | `cyrius deny src/main.cyr` | 23 deps, 0 violations |
| bench | `cyrius bench` | 2/2 bench files, 18 hot-path benches |
| **aggregate** | **`cyrius audit`** | **exits 0** — but see below |


⚠ **`cyrius audit` exiting 0 is necessary, not sufficient — twice over.**
It prints `scope: src`, so its fmt / lint / docs legs never touch `tests/` or
`benches/`; a suite with five >120-char lines passed it clean (found 3.5.1). And
`cyrius test` does not forward `-D`, so its tests leg only ever compiles the
logging-OFF half (found 3.4.0). CI closes both — a tests/benches lint step and
`scripts/check-logging.sh`. **What the aggregate covers is worth re-checking
rather than assumed.**

**`cyrius audit` works again as of this pin.** Through 3.1.1 it skipped
dependency resolution before compiling its test and bench legs, so both failed
with spurious *"undefined variable F64_ONE / SYS_WRITE"* — reproducible
identically in the sibling `naad` 2.1.0, hence a toolchain bug rather than a
svara defect, and the workaround was to gate on the individual tools. On 6.5.35
it resolves deps first (`4 deps resolved`) and runs fmt · lint · docs · tests ·
bench green. The per-tool commands still work and remain the finer-grained form.

✅ **CI runs this gate as of 3.3.1.** `.github/workflows/ci.yml` runs
`cyrius audit`, `cyrius fuzz` and `cyrius deny`, asserts the installed toolchain
equals the manifest pin *before* `cyrius deps`, and fails if `dist/` is stale.
Before 3.3.1 it ran install → deps → build → `cyrius test` and nothing else, so
every other gate existed only on a developer's machine — and `release.yml`
inherited that.

All the pre-port Rust docs have now been swept: `README.md` / `CONTRIBUTING.md`
(2026-08-26, by hand) and `architecture/overview.md`, `integration-guide.md`,
`guides/testing.md`, `threat-model.md` (3.3.1).

⚠ The `cyrius fmt` / `cyrius doc` wrappers used to mangle their arguments; on
this pin `cyrius fmt <file>` **rewrites in place** (it does not print to stdout).
`cyrfmt` / `cyrlint` / `cyrdoc` from `~/.cyrius/bin` remain the direct forms.

## Dependencies

Pinned tags as of **3.15.2**, the same as 3.15.0's; see [`dependency-watch.md`](dependency-watch.md) for
the upgrade policy and the symbols svara actually consumes.

| Dep | Pin | Declared | What svara uses |
|---|---|---|---|
| **hisab** | `3.6.0` | `[deps.hisab]` | `num_fft` + `num_neumaier_sum` (spectral.cyr), `calc_monotone_cubic_checked` (glottal.cyr, for the contours), `ease_in_out_smooth` (phoneme / trajectory / sequence) |
| **naad** | `2.3.6` | `[deps.naad]` | `filter_biquad_*` + `NAAD_FILTER_NOTCH`/`_BANDPASS` (tract.cyr), `noise_*` + `modulation_lfo_*` + `Lfo_set_depth` + the `NoiseGenerator`/`Lfo` accessors, and since 3.15.0 `MODULATION_SH_SEED` + `xorshift32_signed_f32` (glottal.cyr), `naad_is_err` (both) |
| **goonj** | `2.4.0` | `[deps.goonj]` | nothing directly — the naad bundle references it, so it must resolve from this manifest |
| **sakshi** | `2.7.1`, the leaf 6.7.24 ships | `[deps].stdlib` (3.6.4; a package through hisab before) | `src/logging.cyr`, only under `-D LOGGING`; also goonj's logging backend |

**stdlib** (`[deps].stdlib`) — syscalls, string, alloc, str, fmt, vec, io, args,
assert, math, ganita, tagged, result, fnptr, bench, sakshi, `freelist` for the scratch
svara keeps in globals, `thread` for `tests/concurrency.tcyr` (nothing in `src/`
creates a thread), and since 3.15.0 `hashmap` and `bayan`, which carry the JSON
codecs. An entry file that includes a `#derive(Serialize)` module still includes
those two itself. Consumers of `dist/svara.cyr` need to name none of them: the
bundle's `# Requires` block names `freelist` and `bayan`.

> Decision (2026-07-03): glottal's noise + vibrato use the **full naad bundle**
> (per user choice), pulling goonj + sakshi transitively — maximally faithful to
> shipped 2.0.0-default behavior.

⚠ **naad renames land as compile-time breaks, not silent ones.** 2.1.3 moved
`ERR_* → NAAD_ERR_*` (inert here: svara's codes are `SVARA_ERR_*`) and 2.2.0
moved `FILTER_* → NAAD_FILTER_*`, `VOICE_* → NAAD_VOICE_*` and six bare helpers
(`lerp`, `rms`, `peak`, `normalize`, `chromagram`, `crossfade_equal_power`) under
`naad_`. Only the two `FILTER_*` constants reached svara. On any future bump,
diff the used-symbol set against the new bundle before assuming a clean build.

## Consumers

Six repos name svara in their manifests, read on 2026-12-24:

| Repo | svara | cyrius | naad / hisab / goonj | what it calls |
|---|---|---|---|---|
| dhvani 2.11.3 | 3.14.0 | 6.7.18 | 2.3.5 / 3.5.0 / 2.3.2 | the glottal source, the tract, the phoneme and sequence renders, through `voice_synth` |
| prani 2.3.3 | 3.14.0 | 6.7.18 | 2.3.5 / 3.5.0 / 2.3.2 | the glottal source, the tract and vowel targets |
| hoosh 3.0.2 | 3.14.0 | 6.7.24 | 2.3.6 / 3.6.0 / 2.4.0 | the context path, `POST /v1/audio/speech` |
| shabda 3.2.0 | 3.14.0 | 6.7.18 | through svara | events, sequences and `svara_sequence_render` |
| shabdakosh 3.2.0 | 3.14.0 | 6.7.18 | through svara | the phoneme numbers and `svara_phoneme_class` |
| vansh 0.2.0 | 3.14.0 | 6.7.24 | 2.3.5 / 3.6.0 / 2.3.2 | the voices; it speaks through shabda |

jalwa 1.5.2 gets svara through dhvani and calls nothing of it. A consumer that takes 3.15.0
moves cyrius (to 6.7.23 or later), hisab, naad and goonj in the same step. kiran 2.0.0, being
ported, takes svara 3.15.0 and speaks on the context path, with a copy of the stream's loop of its own.

## Serde — 22 derived types, and a decided boundary

Cyrius ships `#derive(Serialize)` (emits `Type_to_json` / `_from_json` /
`_from_json_str` over bayan's typed DOM); 6.3.40 added f64-field support.
**`bayan` is opt-in** — `include "lib/bayan.cyr"` plus `lib/hashmap.cyr` — so any
entry file that includes a deriving module needs both, or the codecs are undefined at
link. The manifest names the two since 3.15.0, which vendors them.

The static data tables stay embedded pure functions: a synth library should not carry
a runtime data file, and they were never serde in the Rust. `Quality` and the other
Rust `Serialize` enums are integers here, so they round-trip wherever they are fields.

**Derived directly (22).** Configuration and data: `SvFormant`,
`SvVowelTarget`, `SvVoiceProfile`, `SvEffortParams`, `SvPhonemeEvent`,
`SvNasalization`, `SvVOT`, `SvRenderProgress` (3.0.0) · `SvSmoothedParam`,
`SvRng`, `SvF0Point`, `SvProsodyContour`, `SvPhonemeSequence` (3.2.0) ·
`SvSpectrum` (3.3.0 — already flat, only wanted the annotations). State
companions: `SvGlottalState`, `SvVocalTractState`, `SvKeypointState`,
`SvTrajectoryState`, `SvSynthCtxState`, `SvSynthesisPoolState`,
`SvBatchRendererState`, `SvRenderOutputState` (3.3.0).

**Engine types reach JSON through a companion, never directly** —
`SvGlottalSource`, `SvVocalTract`, `SvFormantKeypoint`, `SvTrajectoryPlanner`,
`SvSynthCtx`, `SvSynthesisPool`, `SvBatchRenderer`, `SvRenderOutput`. Each holds
a nested struct pointer, a raw buffer, or a foreign naad handle. `save` flattens,
`restore` rebuilds and **validates** (a decoded state is externally-authored
data). `SvFormantFilter` needs no companion of its own: its state is
(formants, sample_rate) and `svara_tract_restore` rebuilds it.

⚠ **One thing restore does not reproduce, pinned by a test that asserts the
divergence exists rather than warning about it:** filter delay lines are not
state — Rust's `set_formants` discards them on every call too, so there is
nothing there a caller could have relied on. `lip_prev` and
`interaction_feedback`, which svara owns, *are* carried.

✅ **naad's handle state IS carried, as of 3.3.2.** 3.3.0 shipped claiming the
opposite. naad puts `#derive(accessors)` on `NoiseGenerator` and `Lfo`, and svara
links against its bundle in one flat namespace, so the PRNG cells and the LFO
phase were reachable all along — `svara_glottal_restore` is now exact with
breathiness and vibrato on, and the test asserts identity where it used to assert
divergence. **The lesson generalises: a foreign type lacks a CODEC, not
necessarily accessors.** Check before concluding a handle is opaque. Still out of
reach: state held in a buffer rather than a scalar (pink noise's octave array).

Round-trip coverage in `tests/serde.tcyr` (161 assertions). The standard is
**behavioural**: a restored sequence renders bit-identical audio, a restored
context renders the same noise-driven fricative *and a fresh one is asserted not
to*, a restored tract matches over 512 samples from a clean filter state.

See [ADR-0002](../adr/0002-serialization-boundary.md).

Three toolchain facts, measured on 6.5.35 rather than read off a changelog:

| Field shape | Encode | Decode |
|---|---|---|
| scalar, `Vec<f64>`, `Vec<iNN>` | ✅ | ✅ |
| `Vec<T>`, T a **flat** derive struct | ✅ | ✅ — `_from_json_str` **only** |
| **nested derive-struct field** | ⚠ garbage | ❌ zeros |

⚠ **Two traps worth knowing before touching a `#derive(Serialize)` struct:**

1. **A nested struct field is laid out INLINE** (`sizeof(ND{tag: i64; inner: NA})`
   is 24 for a 16-byte `NA`) while `#derive(accessors)` gives the same field
   **pointer** semantics. The two derives disagree, so annotating one of svara's
   currently-untyped struct fields (`filter;`, `progress;`, `target;`) to make
   `Serialize` see it would change its layout and silently corrupt live objects.
   Leave them untyped.
2. **There is no skip attribute.** Every field is emitted, so a serialized struct
   may not hold a scratch buffer — the pointer leaks a heap address into the JSON
   and returns dangling. `SvProsodyContour`'s interpolation pair moved to module
   level in 3.2.0 for exactly this reason; the other 3.1.3 scratch fields
   (`SvFormantBank.coeff`, `SvVocalTract.scratch_formants`,
   `SvTrajectoryPlanner.scratch_a`/`_b`) live on types that are not serialized.

**The pairs-form `_from_json` is not usable** for any type with a `Vec<struct>`
field: bayan truncates an array-of-objects value at the first inner comma, so it
returns an empty vec. Silently. Use `_from_json_str`.

## Next

**What is left to do lives in [`roadmap.md`](roadmap.md)**, in order. Do not duplicate
that list here. It begins with the time that crossfades take away and the level of the
hissing consonants, which need the maintainer's decision. 3.7.0 retired `rust-old/`, so
a parity question is asked of tag `3.6.5`
([ADR-0011](../adr/0011-retire-rust-old-keep-its-bar.md) has the recipe).

Two things about the current state that the roadmap depends on and that are
easy to get wrong:

- **`cyrlint`'s "0 untracked deferrals" is accurate and nearly meaningless as a
  completeness signal.** It scans only `.cyr` sources — never Markdown — matches
  twelve literal terms, and counts one "tracked" if the *same line* also contains
  `CHANGELOG`, `roadmap`, `docs/`, `issue`, `See `, `v6.` or `v5.`. That is a
  substring test, not a check that the roadmap says anything. Most of svara's
  real deferral language (`not started`, `not wired`, `blocked on`, `upstream`,
  `known limitation`, `P1`/`P2`) is invisible to it.
- **The port was complete before the oracle went.** A name-by-name sweep of every
  Rust `pub` item found zero missing counterparts, enum parity is exact on all ten
  enums including `Phoneme` at 101/101, and every Rust `#[test]` has a Cyrius
  assertion at least as strong (3.6.5). What the tree no longer has is a quick way
  to ask the Rust a new question: that now costs a tag extraction.
