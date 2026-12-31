# 0019 — A glide on a context moves every 64 samples

**Status**: Accepted (3.15.1)
**Date**: 2026-12-30

## Context

kiran filed that a diphthong is the one sound a frame of a game notices
([issue](../development/issues/archived/2026-12-30-a-diphthong-on-a-context-takes-ten-times-as-long.md)).
`svara_synthctx_voiced` worked out the coefficients of all five formants for every sample of the
glide, as the Rust does. `svara_ph_synth_diphthong` has done so every 64 samples since 3.1.0.

At 48 kHz on a context, male voice, x86_64, cyrius 6.7.24, the lowest of 180 runs in three rounds
that alternated between the two versions, at a load near 4.4 on 16 threads:

| Sound | samples | 3.15.0 | 3.15.1 |
|---|---:|---:|---:|
| /oʊ/ | 10,079 | 5.54 ms | 0.91 ms |
| /eɪ/ | 9,936 | 5.76 ms | 0.90 ms |
| /aɪ/ | 9,936 | 6.75 ms | 0.92 ms |
| /a/, for scale | 9,936 | 0.81 ms | 0.81 ms |

Counted, which does not depend on the load, /aɪ/ retires 0.19 of 3.15.0's instructions.

## Decision

**A diphthong on a context gets new coefficients every 64 samples** (`SV_PH_GLIDE_HOLD`), 1.33 ms at
48 kHz, nasalized or not. `svara_tract_retarget` keeps the resonators' state
([ADR-0015](0015-retarget-the-formant-bank-without-resetting-it.md)). The nasal coupling still rises
sample by sample.

**Each step takes the target of the middle of the samples that it stands for.** The free path takes
that of the first, so its whole glide comes 32 samples late. That is 0.7 ms, which nobody hears, but
a resonator rings for 10 ms and more, and its phase shows it. Both were measured against a glide
worked out for every sample, on the same source, over five diphthongs in three voices:

| Difference from every sample, rms | target of the first | target of the middle |
|---|---:|---:|
| 0.2 s at 48 kHz, the worst of 15 | -11.3 dB | -38.3 dB |
| 0.05 s at 48 kHz, the worst of 15 | -3.3 dB | -31.9 dB |

The cost is the same, so the middle it is.

## Consequences

- **Positive** — a diphthong costs what a vowel does and a tenth more.
- **Negative** — the samples of every diphthong on a context change, in
  `svara_synthctx_synthesize`, the stream, the pool and the batch render, by the -38 dB above. That
  is beside what [ADR-0018](0018-the-vibrato-moves-by-whole-periods.md) changes.
- **Nothing clicks.** A click is a corner, and the second difference of a sound is all of its
  corners: its energy moves by at most 0.3 % over the 15 renders. With the bank built again at each
  step, as before 3.12.0, it is over 1,300 times as much. `tests/synthpaths.tcyr` holds both.
- A step is at most 9 Hz for a man's diphthong of 0.2 s (/ɔɪ/, whose second formant goes from 997 to
  2,322 Hz). It grows as the sound gets shorter, to 35 Hz at 50 ms.
- **Neutral** — two glides are left as they were, since nobody asked and each changes other renders:
  - `svara_ph_synth_diphthong`, the free path's, still takes the first sample's target. The middle
    would change every diphthong of `svara_sequence_render` by up to -11 dB, for the better.
  - `svara_ph_synth_vowel_nasalized`, the free path's diphthong before a nasal, still works its
    coefficients out for every sample, at the old cost.

**The oracle comparisons that moved: one.** In `tests/synthpaths.tcyr`, "every vowel and diphthong,
oral and nasalized, matches the reference bit for bit" compares 108 context renders with 3.9.0's
code. The 20 of diphthongs (five of them, oral and nasalized, at two lengths) are now compared with
that code in steps of 64. The 88 of vowels are compared as before. No comparison with a value from
the Rust moved: `tests/oracle.tcyr` holds no diphthong on a context.

## Alternatives considered

- **The free path's rule as it is.** Both paths would then glide alike, to the bit. They have not
  since 3.1.0, and it would move the context's samples by up to -11 dB for nothing.
- **Fewer samples to a step.** 32 would halve a difference that is already 38 dB down, for twice the
  coefficients.
- **Glide the coefficients between the steps.** Interpolated coefficients of a resonator are not
  those of the formants between, and it adds twenty additions to each sample.
