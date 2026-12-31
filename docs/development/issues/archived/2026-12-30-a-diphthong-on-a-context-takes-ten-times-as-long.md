# A diphthong on a context takes ten times as long as any other sound

**Status:** RESOLVED in 3.15.1, 2026-12-30 (see *Resolution* at the end).
**Placement:** `src/phoneme.cyr`, `svara_synthctx_voiced`.
**Discovered:** 2026-12-30, letting figures speak in kiran (phase 7.3).
**Severity:** Medium for a game: it is the one sound that a frame notices.
**Affects:** svara 3.15.0 (tag `3.15.0`, also `main`), and so `svara_sequence_stream` and `svara_sequence_render_into`.
**Needed by:** kiran 2.0.0 would like it. It has no stand-in.

## Summary

At 48 kHz on a context (x86_64, quiet machine, cyrius 6.7.24):

| Sound | Frames | Time |
|---|---|---|
| /oʊ/ of *closed* | 10,079 | 6.9 ms |
| /eɪ/ of *gate* | 9,936 | 7.5 ms |
| /ɪ/ of *king* | 6,623 | 1.0 ms |
| /s/ | 3,983 | 0.3 ms |

A frame of a game at 60 a second has 16 ms for everything, and three people who say "No!" at once take more than that.

The glide works out the coefficients of all formants for every sample (`svara_vowel_target_interpolate_into` and `svara_tract_retarget` in the loop). `svara_ph_synth_diphthong` has done that every 64 samples since 3.1.0, and `docs/benchmarks.md` names what it brought: 5.4 ms to 0.4.

## What would do

The same 64 samples on a context: 1.3 ms, in which no formant moves by more than a few hertz. `svara_tract_retarget` keeps the state (ADR-0015), so nothing clicks. It changes the samples of every render with a diphthong on a context, so it needs an ADR and a minor, and hoosh hears it.

## Resolution

A glide on a context moves every 64 samples since 3.15.1
([ADR-0019](../../../adr/0019-a-glide-on-a-context-moves-every-64-samples.md)): /oʊ/ takes 0.91 ms where
it took 5.54 on the same machine, /eɪ/ 0.90 for 5.76 and /aɪ/ 0.92 for 6.75. A vowel as long takes 0.81.

Each step takes the target of the middle of its 64 samples, and not of the first as the free path does.
So the samples stay within -38 dB of what a glide worked out for every sample gives, at 0.2 s, where the
free path's rule would have moved them by up to -11 dB. Nothing clicks: the energy of the second
difference moves by 0.3 % at the most (`tests/synthpaths.tcyr`).

Not touched: the free path's diphthong before a nasal, `svara_ph_synth_vowel_nasalized`, still works its
coefficients out for every sample.
