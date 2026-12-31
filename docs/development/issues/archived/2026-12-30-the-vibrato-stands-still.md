# The vibrato stands still, and every voice is 4 % too low

**Status:** RESOLVED in 3.15.1, 2026-12-30 (see *Resolution* at the end).
**Placement:** `src/glottal.cyr`, `svara_glottal_new_period` and `svara_glottal_set_vibrato`.
**Discovered:** 2026-12-30, measuring how high voices are in kiran (phase 7.3).
**Severity:** Medium: every voice profile sets a vibrato, so every voice is off. It changes the sound, so it is a decision (ADR-0011).
**Affects:** svara 3.15.0 (tag `3.15.0`, also `main`) with naad 2.3.7.
**Needed by:** nobody urgently: kiran turns the vibrato off (`src/speech.cyr`, `UPSTREAM(L45)`).

## Summary

A male voice (120 Hz, vibrato of 5 Hz and 4 %) says a vowel under primary stress for half a second. That should be 132 Hz, quivering between 127 and 137 five times a second. It is 126 Hz from the beginning to the end.

Three things in these lines:

```cyrius
var lfo_val = modulation_lfo_next_value(load64(self + SV_GS_VIBRATO_LFO));
# 1 + depth * (lfo_val*2 - 1)
```

1. **The clock.** `modulation_lfo_next_value` moves the LFO on by one sample, and it is called once for each period of the voice. So it turns `f0 / sample_rate` times as fast as it should: 0.014 Hz instead of 5.
2. **The offset.** `lfo_val*2 - 1` is for an LFO from 0 to 1. naad's goes from -1 to 1 unless it is `MODULATION_LFO_UNIPOLAR`. At its start it is 0, so the factor is `1 - depth`: 4 % too low.
3. **The depth counts twice.** `svara_glottal_set_vibrato` gives it to the LFO as well (`Lfo_set_depth`), which multiplies by it, and then it is multiplied by again. What is left of 4 % is 0.3 %.

## What would do

Move the LFO's phase by a whole period, `rate * period / sample_rate`, and take `1 + depth * sin(TAU * phase)`. With an LFO of naad's: its sample rate set to that of the periods doesn't work, since these change, so `Lfo_set_phase` by hand, or a phase of svara's own.

**Done when** the f0 of a long vowel, taken from one period to the next, goes up and down by the depth, at the rate, around the f0 that was asked for. The present suites hold saved states and lengths, and none looks at the pitch.

## Resolution

Repaired in 3.15.1 as proposed, by moving the phase of naad's LFO by whole periods
([ADR-0018](../../../adr/0018-the-vibrato-moves-by-whole-periods.md)). The Rust's other backend does the
same, so its figures are the measure. Measured in the sound, at the f0 that a primary stress gives:

| Voice | asked for | 3.15.0 | 3.15.1 | swing 3.15.0 | swing 3.15.1 | set |
|---|---:|---:|---:|---:|---:|---:|
| male | 132 Hz | 126.1 | 131.3 | 0.06 % | 3.9 % | 4 % |
| female | 242 Hz | 229.2 | 241.1 | 0.03 % | 5.0 % | 5 % |
| child | 330 Hz | 318.4 | 328.3 | 0.03 % | 2.8 % | 3 % |

`tests/pitch.tcyr` looks at the pitch from now on. What is left below the f0 is half the jitter, 0.4 to
0.6 %: in the Rust jitter only ever makes a period longer, and that has been left as it is.
