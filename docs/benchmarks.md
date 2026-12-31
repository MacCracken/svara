# svara — Benchmarks

Hot-path benchmarks for the Cyrius port, reproducing the intent of the Rust's 15
criterion benches (`git show 3.6.5:rust-old/benches/benchmarks.rs`). Source:
[`benches/hotpath.bcyr`](../benches/hotpath.bcyr).

## Running

```sh
cyrius bench                    # auto-discovers benches/hotpath.bcyr
./scripts/bench-history.sh      # runs + appends to benches/history.csv
```

## Measurement method

Per-sample DSP inner loops are **sub-microsecond**, so per-call `clock_gettime`
overhead would dominate a naive per-call timer. Those benches use
`bench_run_batch1/2`, which wraps **one** clock pair around a batch of 1000 calls
and averages over 200 batches (200,000 ops total) — the reported figure is honest
per-op cost. Block and full-render paths run long enough (>100 µs) that per-call
clock overhead is negligible, so they use `bench_run`.

⚠ **Do not write a clock-overhead figure down.** This document used to say
"~240 ns on this host". Since cyrius 6.5.19 `lib/bench.cyr` *measures* the floor
and subtracts it from every sample, and it prints what it measured:

```
[timer floor 1.341us per clock read, measured; subtracted from every sample]
```

**1.34 µs — 5.6× the number that had been written down**, and the spread across
supported targets is ~230× (a clock read is 15–32 ns on macOS arm64, ~3,550 ns on
aarch64 Linux). `bench_clock_overhead_ns()` returns the measured value; that is
the only correct place to read it from.

The batch-timed figures themselves did not move when the instrument changed,
because they never depended on the per-call floor — which is exactly why a stale
comment here was harmless in effect and still worth deleting.

## 3.15.1 against 3.15.0 (x86_64, 2026-12-30)

Same pins (cyrius 6.7.24, naad 2.3.6). A diphthong on a context works its formants' coefficients out
every 64 samples and no longer for each
([ADR-0019](adr/0019-a-glide-on-a-context-moves-every-64-samples.md)). A male voice at 48 kHz, the
lowest of 180 runs in three rounds that alternated between the two versions, at a load near 4.4 on 16
threads. Cycles and instructions are of 20 renders of 0.207 s, the lowest of five runs:

| `svara_synthctx_synthesize` | samples | 3.15.0 | 3.15.1 | cycles | instructions |
|---|---:|---:|---:|---:|---:|
| /oʊ/ | 10,079 | 5.54 ms | 0.91 ms | 0.17x | 0.22x |
| /eɪ/ | 9,936 | 5.76 ms | 0.90 ms | 0.16x | 0.21x |
| /aɪ/ | 9,936 | 6.75 ms | 0.92 ms | 0.14x | 0.19x |
| /ɪ/ | 6,623 | 0.54 ms | 0.54 ms | | |
| /a/ | 9,936 | 0.81 ms | 0.81 ms | 1.03x | 1.00x |
| /s/ | 3,984 | 0.10 ms | 0.11 ms | | |

One sound at a time: a stream of 32 sounds, 87,616 samples or 1.8 s with four diphthongs among them,
takes 16.3 ms, and its longest `svara_stream_next` 1.1 ms. `svara_stream_begin` for it, on a context
that has its memory, takes 6 µs. The lowest of 120 runs, at a load of 12.8.

Nothing else moved: the sweep's nine hot-path probes retire 1.0000 to 1.0001 of 3.15.0's
instructions, a voice with its vibrato among them.

## 3.15.0 against 3.14.0 (x86_64, 2026-12-25)

svara 3.15.0 with its own pins (cyrius 6.7.24, naad 2.3.6) against svara 3.14.0 with its own
(cyrius 6.7.18, naad 2.3.5). Counted, with a load near 4 on 16 threads. Retired instructions do not
depend on load. Cycles do, less than time does; each is the lowest of 7 runs, with the two programs
run in turn.

| | instructions | cycles |
|---|---:|---:|
| glottal source | 0.513x | 0.50x |
| formant bank | 0.492x | 0.49x |
| tract | 0.505x | 0.51x |
| the full chain, `svara_tract_synthesize_into` | 0.510x | 0.48x |
| `svara_phoneme_synthesize`, /a/ | 0.484x | 0.46x |
| `svara_sequence_render_planned` | 0.524x | 0.57x |
| the same, toned | 0.535x | 0.59x |
| tract at Reduced quality | 0.534x | 0.54x |
| tract at Minimal quality | 0.535x | 0.56x |

The new pins alone, with 3.14.0's source, gave 0.49 to 0.54 of the instructions, so the gain is the
compiler's and naad's. svara's part is /a/, from 0.509 to 0.484, by keeping its samples in a vec of
their exact size. By naad's own count, its per-sample biquad went from 335 instructions to 170 with
cyrius 6.7.24 and to 128 with naad 2.3.6, and its white noise from 240 to 148 and to 122.

The timer table below is 3.8.8's, on cyrius 6.7.18, and 3.15.0 has none yet. Its 17 benches were
timed against 3.14.0's, five runs each in turn. In each bench the lowest time of 3.15.0 is under the
lowest of 3.14.0, but the load rose to 15 meanwhile and 3.14.0 took about twice the times below, so
the figures were not kept.

Memory kept, which no row can show. Bytes by one call, a male voice at 44.1 kHz, and in brackets by
sample. The vowels are 0.1 s long, /s/ 0.08 and /n/ 0.06; in the renders of events /a/ has primary
stress, /i/ secondary and the consonants none.

| | samples | 3.14.0 | 3.15.0 |
|---|---:|---:|---:|
| `svara_phoneme_synthesize`, /a/ for 0.1 s | 4,410 | 68,512 (15.5) | 38,200 (8.7) |
| `svara_sequence_render_planned`, /a i/ | 9,701 | 135,736 (14.0) | 82,216 (8.5) |
| `svara_sequence_render_planned`, /s a n i/ | 15,257 | 136,128 (8.9) | 127,056 (8.3) |
| `svara_sequence_render`, /a i/ | 7,496 | 149,728 (20.0) | 144,104 (19.2) |
| `svara_sequence_render`, /s a n i/ | 8,642 | 263,400 (30.5) | 201,408 (23.3) |
| a warmed batch render, /a n i/ | 12,082 | 131,592 (10.9) | 97,120 (8.0) |
| a warmed pool batch, /a s i/ | 12,348 | 131,152 (10.6) | 98,808 (8.0) |

3.15.0 keeps the output at 8 bytes a sample, and what the render builds beside it. 3.14.0 rounded the
output up to a power of two, so what it kept depends on the length: 8.2 to 16.2 bytes a sample for /a/
from 0.05 to 0.60 s, in steps of 10 ms, against 8.1 to 9.3 now. `svara_sequence_render` keeps each
phoneme's own samples too.

## Results (x86_64, single core, 2026-11-16, cyrius 6.7.18, svara 3.8.8)

The 3.8.x performance lane closed at 3.8.8, so this table is measured across it. Each
figure is the lowest of three `cyrius bench` runs, with 3.8.2's benches built from its
tag and run in turn with 3.8.8's, so host load lands on both columns alike. The load was
near 3 on 16 cores. The 3.8.2 column reproduces 3.8.2's own published table to within a
nanosecond or two a row, so the two columns are comparable. Rows marked ★ are the four
Rust benches svara had no counterpart for until 3.8.2, on the Rust's own inputs; their
Rust medians are in [`benchmarks-rust-v-cyrius.md`](benchmarks-rust-v-cyrius.md).

| Benchmark | 3.8.8 | 3.8.2 | ratio | Notes |
|---|---|---|---:|---|
| glottal `next_sample` (Rosenberg) | ~43 ns | ~48 ns | 0.90 | periodic pulse + jitter/shimmer |
| glottal `next_sample` (whisper) | ~70 ns | ~72 ns | 0.97 | noise-only excitation |
| glottal `next_sample` (creaky) | ~58 ns | ~63 ns | 0.92 | LF + irregular period timing |
| formant filter `process_sample` | ~73 ns | ~85 ns | 0.86 | bandpass bank, one record per slot, active slots only, + DC blocker |
| tract `process_sample` (Full) | ~114 ns | ~134 ns | 0.85 | **includes the formant bank**, + nasal + subglottal + lip + feedback |
| formant filter `process_block` 1024 | ~88.8 µs | ~106 µs | 0.84 | ~87 ns/sample amortized |
| tract `synthesize_into` 1024 | ~154 µs | ~184 µs | 0.84 | **the full chain** — glottal → tract, ~150 ns/sample |
| ★ tract `synthesize_into` 1024 (Reduced) | ~128 µs | ~158 µs | 0.81 | no subglottal, no interaction (Rust: 13.27 µs) |
| ★ tract `synthesize_into` 1024 (Minimal) | ~126 µs | ~155 µs | 0.81 | no nasal, subglottal, interaction or lip (Rust: 13.17 µs) |
| phoneme synth /a/ (vowel) | ~368 µs | ~445 µs | 0.83 | 0.05 s render (~2205 samples) + alloc |
| ★ phoneme synth /a/ female, 0.1 s | ~728 µs | ~876 µs | 0.83 | 4410 samples (Rust: 84.68 µs) |
| phoneme synth /s/ (fricative) | ~133 µs | ~167 µs | 0.80 | noise excitation path |
| phoneme synth /ai/ (diphthong) | ~424 µs | ~482 µs | 0.88 | control-rate formant coefficients (3.1.0) |
| sequence render (3 phonemes) | ~1.45 ms | ~1.88 ms | 0.77 | per-phoneme synth + variable crossfade |
| ★ sequence render (10 phonemes) | ~3.81 ms | ~5.04 ms | 0.76 | the Rust's ten events (Rust: 443.2 µs) |
| `render_planned` (3 phonemes) | ~9.75 ms | ~10.6 ms | 0.92 | per-sample formant interpolation + tract re-target |
| `render_planned` toned | ~12.2 ms | ~13.1 ms | 0.93 | as above, plus a per-sample prosody contour lookup |

The entries below say what each release of the lane changed, with retired-instruction
and cycle counts against the release before it. Those counts are what this host
resolves; a single timer run does not.

**3.8.5 took the rest of the per-sample path off derived accessors**, 84 uses from the
glottal source to the DC blocker. Against 3.8.4, min of 9 interleaved runs on an
otherwise idle host, bit-identical:

| Probe | instructions | cycles |
|---|---:|---:|
| glottal source, 2M | 0.947x | 0.982x |
| formant filter, 1M | 0.960x | 0.959x |
| tract `process_sample`, 1M | 0.954x | 0.955x |
| `synthesize_into` 500 × 1024 | 0.952x | 0.924x |
| phoneme /a/ × 100 | 0.956x | 0.929x |
| `render_planned`, toned, × 20 | 0.992x, 0.993x | 0.990x, 0.992x |

⚠ **Check the host before trusting cycles.** Two earlier runs of the same pair, made
while another job held a load of 12 to 15, put the toned render at 1.144x and then 0.796x
its cycles. The instruction counts did not move in any of the three.

**3.8.4 laid the formant bank out one record per slot, at `const` offsets.** Three
`cyrius bench` runs on 3.8.4, at a load near 5 and not interleaved, had the unchanged
glottal source 10% slower than the 3.8.2 rows, so no timer run resolved the change. Retired instructions and cycles against 3.8.3, min of 9
interleaved runs, bit-identical:

| Probe | instructions | cycles |
|---|---:|---:|
| formant filter, 1M samples | 0.951x | 0.897x |
| tract `process_sample`, 1M | 0.970x | 0.895x |
| tract Reduced, Minimal | 0.963x, 0.962x | 0.897x, 0.902x |
| `synthesize_into` 500 × 1024 | 0.977x | 0.937x |
| phoneme /a/ × 100 | 0.979x | 0.943x |
| `render_planned`, toned, × 20 | 0.965x, 0.971x | 0.948x, 0.956x |

The layout alone, through `#derive(accessors)`, retired 5.4% *more* instructions than
3.8.3, in 3.1% fewer cycles. On cyrius 6.7.18 a derived getter costs 2 instructions more
than a `load64` and a setter 6 more than a `store64`. The 3.8.4 CHANGELOG entry has
the four forms of the slot loop measured.

**3.8.3 changed memory, not time.** Its retired
instructions are within 0.3% of 3.8.2's on every probe but phoneme /a/, at 0.984x,
which no timer here resolves. What moved is the arena each render keeps, which no
row above can see. Bytes kept per output sample, male voice at 44.1 kHz:

| Render | 3.8.2 | 3.8.3 |
|---|---:|---:|
| `svara_phoneme_synthesize`, /a/ for 0.1 s | 38 | 15 |
| `svara_sequence_render`, four phonemes | 81 | 24 |
| `svara_sequence_render_planned`, the same four | 27 | 10 |
| a warmed batch render or pool batch, three events | 21 | 10 |

A vec doubling from 16 slots had kept each output about four times. Now each render
keeps one buffer rounded up to a vec's capacity (exactly its samples since 3.15.0), and
`sequence_render` also keeps one exact buffer per phoneme. `tests/allocbudget.tcyr` pins every row.

**3.8.2 took the tract chain to 0.744x of 3.8.1's retired instructions and 0.709x
its cycles**, bit-identical. A component profile put 59% of `tract process_sample`
in the formant bank, which ran all eight slots for five formants. Four changes:

| Change | tract instructions | tract cycles |
|---|---:|---:|
| the bank skips slots past `count` while that is exact: no coefficients there, no state, finite input | -18.0% | -16.6% |
| the tract keeps its quality's four flags as bits, set with the quality, instead of four calls a sample | -3.3% | -8.6% |
| a converged, finite smoother returns at once | -3.7% | -3.5% |
| `svara_formant_filter_process_sample` written as one expression, so cyrius inlines it | -0.6% | -1.0% |

The quality tiers gain most: Reduced 0.702x instructions and 0.619x cycles, Minimal
0.695x and 0.672x.

⚠ **Most of the gain since 3.5.3 is the toolchain, not svara.** The pin went from
cycc 6.5.35 to cyrius 6.7.18 in that time. Against 3.6.2 on the same toolchain, 3.6.3
retires 3.1% *more* instructions in `render_planned` and 2.6% more in the toned
render, because a correctness fix copies each sample's formant target. Every other
probe is within 0.01%. `scripts/sweep/compare.py` measures that with retired-
instruction counters, which this host's timers cannot resolve. See the 3.6.3
CHANGELOG entry and roadmap 3.8.x.

**3.8.1 cut `render_planned` to 0.845x of 3.8.0's retired instructions, and the toned
render to 0.840x; both run in about 0.80x the cycles.** The output is bit-identical.
The rows in the table above predate it. A component profile said where the
instructions went, per 20 renders of the probe's three phonemes (3,196 M in all):

| Component | M instructions | Share |
|---|---:|---:|
| `svara_tract_set_formants_from_target`, nearly all of it the bank rebuild's `cos`, `sin` and `sinh` | 1,832 | 57% |
| `svara_trajectory_formants_at_into` | 664 | 21% |
| the glottal source and tract per sample | 468 | 15% |
| the toned path's `svara_prosody_f0_at` | +627 on the toned render | |

Four changes took it down:

| Change | `render_planned` instructions |
|---|---:|
| memoize each bank slot's trig on its exact frequency, bandwidth and sample rate | -6.9% |
| validate the target, then write it straight into the tract's record | -5.8% |
| compute per-event values once per event, not per sample | -2.0% |
| skip retuning the nasal notch to the place it already has | -0.8% |

and on the toned render, filling the tone contour's buffers once per event takes
2.6% more. `svara_trajectory_formants_at_into` was left as it is: its cost is the
ten-component Catmull-Rom arithmetic, with no exact shortcut.

Per-release deltas are not tracked in this table — `benches/history.csv` has one
row per benchmark per run, which is the honest place for them. A single run on
this host is not trustworthy on its own: an unrelated run showed
`glottal next_sample` moving 79 → 121 ns on code that had not changed. **Compare
by building both trees and interleaving the runs**, taking the minimum of each;
that is how 3.5.0's −6% was established.

A full glottal → tract per-sample chain is **≈ 0.15 µs/sample**, i.e. roughly
**150× real-time** at 44.1 kHz on one core — measured end to end by
`tract synthesize_into 1024`, not derived (the table's ~150 ns/sample at 3.8.8;
3.8.2 measured 0.18 µs, 3.6.3 0.25 µs and 3.5.3 0.35 µs).

⚠ **Do not add the per-unit rows together to get the chain cost.** `tract
process_sample` **already contains** `formant filter process_sample` — the tract
calls the formant filter (`src/tract.cyr`). Summing glottal + formant + tract
double-counts the bank and was how this figure was computed until 3.5.3, which
understated svara by ~1.6×. The chain is measured directly by
`tract synthesize_into 1024` (glottal → tract, per sample). The sum glottal + tract
came within 1 ns of it at 3.8.2; at 3.8.8 it is 157 ns against 150, since one loop over
both runs a little better than the two benches apart.

Every row is within a few percent of the 3.1.0 run — host noise, not a toolchain
effect. The 6.4.13 → 6.5.35 bump changed the *instrument* (measured timer floor,
self-sizing `bench_run` batches) without moving svara's numbers, because the
per-sample benches already batch-timed.

### Reading the numbers

- The diphthong render used to be the outlier (~5.4 ms) because it re-derived
  formant targets on every sample as the vowel glides. **3.1.0 moved that to a
  control rate of 64 samples** — it now sits at ~0.92 ms, in line with a steady
  vowel and *faster* than the Rust oracle, which still re-solves per sample.
- A same-machine head-to-head ([`benchmarks-rust-v-cyrius.md`](benchmarks-rust-v-cyrius.md))
  puts the real per-DSP-unit gap at **10–38×** (formant bank 38×, tract 19×,
  glottal 15×, vowel 10×) — NOT the "~3–5×" earlier estimated here. Cyrius emits
  scalar code (no auto-vectorization) and the SOA bank loop LLVM vectorized runs
  scalar `load64`/`store64` + f64-op overhead here. Addressable via SIMD + FMA —
  see the roadmap's SIMD section (3.x.x). Still comfortably real-time in absolute terms.

⚠ **The two `render_planned` rows are the ones a timer measures badly.** 3.1.3
took that path from 1,121 to 33 bytes of never-freed arena per output sample
(34x), and wall clock moved only 20.6 → 18.6 ms — a bump allocation is a pointer
add. The metric that mattered is pinned in `tests/allocbudget.tcyr` as marginal
arena bytes per sample, not here. Anything that trades memory for time needs the
same treatment.

## Changing a hot path

The 3.8.x performance lane (3.8.0 to 3.8.8) worked to the notes below, and they hold
for the next change to a per-sample path. The lane's results are in the table above and
in each release's entry.

prani measured its port 15.7× slower than its Rust oracle, and float width is not the
cause ([ADR-0008](adr/0008-the-synthesis-core-stays-f64.md)). naad found the same
arithmetic costs 22.7 ns through accessors and one call per sample, and 9.5 ns in one
loop in locals (cyrius 6.7.18). Shape is the lever svara still has.

⚠ **Measure the right thing.** A bump allocation is a pointer add, so removing 1.1 KB
of it per sample moved `render_planned` only 20.6 → 18.6 ms. The cost that mattered
was arena bytes, which no timer can see. Anything trading memory for time needs the
`tests/allocbudget.tcyr` treatment, and a timing gap needs checking against retired
instructions.

**Profile by component first.** 3.8.1 counted retired instructions per call for
each piece of `render_planned`'s loop and found 57% in the bank rebuild's trig, where
the roadmap had pointed at a 4.3% copy. The 3.8.1 entry above has the table, and the
method is a scratch probe that replays each component the number of times a render
does, timed with `scripts/sweep/compare.py`'s `counters`.
`svara_trajectory_formants_at_into` is the largest piece left there, at about a
quarter of the loop now, and has no exact shortcut.

**Call overhead counts in cycles.** 3.8.2 replaced four predicate calls a sample with
bits read once: 3.3% of the tract's instructions but 8.6% of its cycles. Through cyrius
6.7.22 `#inline` took a body under 32 tokens with no `var` or control flow; 6.7.23 takes
larger ones, and svara has not tried them.

**An accessor is as cheap as an offset now.** Measured on all nine probes at cyrius
6.7.24, svara's per-sample code retires the same instructions either way, so write
whichever reads better. Through 6.7.22 it was not so: a derived getter retired 2
instructions more than a `load64`, a setter 6 more than a `store64`, and each kept a jump. 3.8.4 wrote
the bank's slot record as `const` offsets and the bank went to 0.951x its instructions
and 0.897x its cycles. 3.8.5 did the same for the 84 accessor uses left on the per-sample
path, glottal source to DC blocker, and the chain went to 0.952x its instructions. `render_planned` moved
only to 0.992x: its loop's cost is the retargeting, which still reads through accessors
and was not worth rewriting for under 1%. The offsets are unnecessary now, not wrong; since
3.15.0 each is an `offsetof`.

⚠ **Record negative results.** 3.5.0 measured `#inline` on the four per-sample quality
predicates at +0.7% and reverted it, and `src/lod.cyr` says so. A change with no
measured effect does not earn a place in the source. 3.8.6 closed two items this way:
- **naad's block forms do not fit the tract.** Its interaction feedback ties every
  stage to the last output, so the subglottal resonator and the nasal notch run inside
  the loop. Noise filled ahead would put the generator past the samples consumed, which
  the glottal save / restore reads. What a block form would save was in naad's
  per-sample functions, and naad 2.3.6 wrote them that way (svara 3.15.0).
- **The glottal source and tract `svara_sequence_render` builds per phoneme** cost
  41,310 instructions and 2,272 bytes: 0.43% of a 0.08 s /a/, and under a byte a sample
  against the render's 24. A reset that gives a fresh object's bits would be a second
  constructor to keep in step for that. Not taken; `svara_sequence_render_into` already
  avoids them. (3.15.0 wrote that reset for contexts, where a server keeps the bytes for
  every request, and each constructor runs over the same code, so there is nothing to keep
  in step.)

## History

`benches/history.csv` accumulates one row per benchmark per run
(`timestamp,git_rev,benchmark,avg_us`) so regressions are visible across commits.
