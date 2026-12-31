# 0018 — The vibrato moves by whole periods, around the f0 asked for

**Status**: Accepted (3.15.1)
**Date**: 2026-12-30

## Context

kiran measured how high svara's voices are and filed what it found
([issue](../development/issues/archived/2026-12-30-the-vibrato-stands-still.md)). A male voice at
120 Hz with a vibrato of 5 Hz and 4 %, saying a vowel under primary stress, should swing between
127 and 137 Hz five times a second. It stood at 126 Hz from beginning to end. Every voice profile
sets a vibrato, so every voice was off: by its whole depth, 3 to 5 %, always downwards.

Three faults lay in two lines of `svara_glottal_new_period` and `svara_glottal_set_vibrato`:

| Fault | What it did |
|---|---|
| The clock | `modulation_lfo_next_value` moves naad's LFO on by one sample, and was called once for each period of the voice. A vibrato of 5 Hz turned `f0 / sample_rate` times as fast: 0.014 times a second at 132 Hz and 48 kHz. |
| The offset | `lfo_val * 2 - 1` is for an LFO from 0 to 1. naad's goes from -1 to 1. At its start it is 0, so the factor was `1 - depth`. |
| The depth | It went to the LFO, which multiplies by it, and was multiplied by again. Of 4 % were left 0.3 %. |

**The Rust does the same, and it also does it right.** Its glottal source had two backends. The
shipped one, on naad's LFO, is what svara ported, with a comment that says the LFO is unipolar. The
other, for a build without naad, keeps a phase of its own, moves it by `rate / sample_rate` for each
sample, and takes `1 + depth * sin(phase)` when a period begins
(`git show 3.6.5:rust-old/src/glottal.rs`, lines 412 to 419 and 513 to 527). Both were built and run
for this, at 48 kHz without jitter, for 132 Hz, 5 Hz and 4 %:

| The oracle's | lowest | highest | periods in the first second |
|---|---:|---:|---:|
| own phase (`--no-default-features --features std`) | 126.72 Hz | 137.28 Hz | 132 |
| naad's LFO (the default) | 126.72 Hz | 132 Hz, the first period only | 127 |

So the bar "matches what the Rust did" gives two answers here, and only one of them is what both
comments, the README and the voice profiles describe.

## Decision

**The vibrato is the oracle's own-phase one.** When a period begins, the LFO's phase goes on by the
period that has just ended, `rate * period / sample_rate` turns, whole turns dropped, and the
period's f0 is `f0 * (1 + depth * sin(2 pi phase))`.

- naad's LFO stays the oscillator (`modulation_lfo_raw_sample`), and svara moves its phase. It keeps
  its own depth of 1. Its rate is still the one that `svara_glottal_set_vibrato` gives it and naad
  accepts.
- The saved state does not change its form: `lfo_phase` is the phase of the vibrato, as before. A
  document from 3.15.0 restores, and swings on from there.
- `tests/pitch.tcyr` looks at the pitch, which no suite did: against the table that the oracle's
  own-phase backend prints, against the law at every period start, and in the sound itself, by how
  far each period of a rendered vowel is from the next.

## Consequences

Measured in the sound, two seconds of /a/ under primary stress, by every render path (the three
agree to 0.1 Hz):

| Voice | asked for | 3.15.0 | 3.15.1 | swing 3.15.0 | swing 3.15.1 | set |
|---|---:|---:|---:|---:|---:|---:|
| male | 132 Hz | 126.1 | 131.3 | 0.06 % | 3.9 % | 4 % |
| female | 242 Hz | 229.2 | 241.1 | 0.03 % | 5.0 % | 5 % |
| child | 330 Hz | 318.4 | 328.3 | 0.03 % | 2.8 % | 3 % |

- **Positive** — a voice is as high as it was asked to be, and a vibrato is heard. kiran can stop
  turning it off.
- **Negative** — every voiced sample of a voice with a vibrato changes, in every render path. With
  the vibrato's rate at 0 nothing does, bit for bit, on x86_64 and on aarch64: 3,212,911 values from
  all paths, the context's diphthongs left out
  ([ADR-0019](0019-a-glide-on-a-context-moves-every-64-samples.md)).
- **Negative** — levels move with the pitch, since a harmonic that comes closer to a formant is
  louder. Half a second in the default voices, 3.15.0 to 3.15.1: a man's /a/ gains 2.1 dB, /u/
  8.4 dB, and /i/ loses 7.7; a woman's /a/ gains 9.3.
  [ADR-0014](0014-the-rosenberg-pulse-and-its-speed-quotient.md) had set the pulse's gain by the
  man's /a/. It is left as it is: setting it again would change the level of voices without a
  vibrato, which are right.
- **Neutral** — a voice still lies half its jitter below its f0, 0.4 to 0.6 % in the presets, 7 to
  10 cents. `svara_rng_next_f32` is never negative, where the Rust's comment promises -1 to 1, so
  jitter only ever makes a period longer. That is the Rust's code in both backends, noted in
  `src/rng.cyr` since the port. It is another decision.

**The oracle comparisons that moved: none.** Every suite of 3.15.0 passed with this change alone,
`tests/oracle.tcyr` included. The Rust's tests hold lengths, finiteness and orders of level, and
none the pitch, which is why the fault lived. Of the sweep's sections `phonemes`, `ctx`, `pool`,
`glottal`, `seq`, `spectrum`, `batch` and the spectrum in `json` moved, and `tract`, `prosody`,
`traj`, `bridge`, `misc` and `contours` did not.

## Alternatives considered

- **Give the LFO the voice's f0 as its sample rate.** Its rate per call would be right, but the
  periods change with the vibrato itself, jitter, tone and stress, so it would have to be set again
  before every call, and it drops one turn at most, where a creaky period can hold several.
- **A phase of svara's own, and no LFO.** It is the Rust's other backend as it stands. It would add
  a field and leave naad's handle, its state in the saved documents and its checks without a use.
- **Unipolar mode and the old formula.** It repairs the offset alone.
- **Turn the vibrato off in the profiles.** What kiran did. Speech hardly needs one, but a caller
  who sets it should get it.
