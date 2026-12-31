# 0020 — A refused allocation is an error, not the end

**Status**: Accepted (3.15.1). Replaces the entry PH-3 of
[ADR-0009](0009-what-the-3-6-3-audit-leaves-open.md).
**Date**: 2026-12-30

## Context

[ADR-0009](0009-what-the-3-6-3-audit-leaves-open.md) left svara's small allocations unchecked. When
one was refused, svara wrote to address 0 and the process ended. Its reason was that "checking all
52 raw `alloc` sites would add a branch to each for no change in outcome", since the Rust aborts
there too.

Two consumers have since shown that the outcome does change:

- **kiran** is a game engine. A voice that cannot be made is a figure that stays silent; a fault is
  the end of the game. It opened an arena that is large enough for everything svara might take
  before it called svara at all.
- **prani** reports each refusal of its own and of naad's (its ADR-0008), and its roadmap waits for
  svara's: of 29 allocations of a wolf's tract, 18 ended the process.

Nor was the end always at once. `svara_synthctx_new` made 33 requests. Refusing each in turn on
3.15.0 ended the process 21 times, answered an error 8 times, and **4 times answered a context that
looked whole** and faulted at its first vowel.

## Decision

**Whatever makes an object, or renders, answers `SVARA_ERR_COMPUTATION` when any of its memory is
refused.** That code already meant this wherever svara reported it.

- **Constructors** that used to answer nothing but a pointer now can answer that code: the voice
  presets, targets, formants, `svara_rng_new`, `svara_smooth_new`, `svara_sequence_new`, contours,
  plans, events' copies, saved states. `svara_phoneme_event_new`, `svara_phoneme_event_with_tone`
  and `svara_phoneme_event_copy` answer 0, as `svara_phoneme_event_new_a` has since 3.15.0.
- **A function that takes what another has just made hands its error on**, so the two can stand in
  one expression: `svara_synthctx_new(svara_voice_new_male(), sr)`, the `svara_voice_with_*` chain,
  `svara_sequence_push(seq, svara_phoneme_event_new(...))`. `svara_is_refused(p)` is the question
  they ask: 1 for 0 and for a negative code.
- **What answered nothing now answers a code**: `svara_sequence_push`, `svara_batch_push`,
  `svara_batch_extend`, `svara_prosody_apply_stress`. They carry no `#must_use`, so that programs
  that ignore it compile as before.
- **A render that has to build a source or a filter** answers `SVARA_ERR_COMPUTATION` for refused
  memory and `SVARA_ERR_ARTICULATION` for the rest (`svara_err_articulation`), so that a caller can
  tell the two apart.
- **A stream takes its memory first.** `svara_stream_begin` lets the context take what all of its
  sounds will need (`svara_synthctx_prepare`), so `svara_stream_next` allocates nothing, and the
  loops around it refuse before their first sample.

**Still the end of the process**, for ADR-0009's reason, which stands: `svara_spectral_rms_level`,
the other measures of a spectrum, and `svara_prosody_f0_at` answer a number, and any number would be
believed (`svara_alloc_refused`). `svara_spectrum_estimate_formants` answers a vec, which leaves room
for an error, so it moved. `svara_seq_crossfade`, kept as the reference in the Rust's shape and
called by no render, still grows its output with `vec_push`.

## Consequences

- **Positive** — `tests/allocrefused.tcyr` refuses every request of 66 functions, of the free
  synthesis of all 101 phonemes and of the nasalized vowels, once alone and once with every later
  one: 10,028 refusals, 10,028 errors, no fault. The same counted from outside, one process for each
  refusal:

  | | 3.15.0: ended / error / looked whole | 3.15.1: error |
  |---|---|---:|
  | `svara_synthctx_new` | 21 / 8 / 4 | 30 of 30 |
  | `svara_phoneme_synthesize`, /a/ | 30 / 9 / 0 | 37 of 37 |
  | `svara_sequence_render`, three phonemes | 67 / 12 / 0 | 77 of 77 |
  | `svara_sequence_render_planned`, the same | 55 / 9 / 0 | 64 of 64 |
  | `svara_sequence_render_into`, the same | 43 / 13 / 2 | 54 of 54 |

- **Positive** — no sample changes, and no render takes more memory. Vecs whose length is known are
  made at that length.
- **Negative** — a caller that ignores the answer of a constructor still faults, and now at a small
  negative address or just above 0, where it was always just above 0.
- **Negative** — a new constructor has to check too. A row for it in the suite's list is what finds
  a forgotten one.

## Alternatives considered

- **Keep PH-3.** Its premise was one outcome for all, and it no longer holds.
- **Answer 0 everywhere**, as the event constructors do. Most constructors already had codes, and
  `svara_is_err(0)` is false, so a caller that asks as the guide says would go on with 0.
- **An out-of-memory code of its own.** `SVARA_ERR_COMPUTATION` has meant this since 3.1.3, and
  consumers map the codes there are.
- **End the process with a message.** What the Rust does. It is what the consumers cannot use.
