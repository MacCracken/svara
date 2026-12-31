# 0021 — Constructors take an Allocator

**Status**: Accepted (3.15.2)
**Date**: 2026-12-31

## Context

For each sentence that a figure says, kiran makes a voice, a sequence and a synthesis context, and
has all of it take its memory before the first sound. It comes from `alloc()`, which keeps everything
until the program ends. kiran led `alloc()` into an arena with `alloc_push` and gave the arena back
when the sentence was over. `alloc_push` refuses for good once a program has started a thread, by the
stdlib's design, and most games have one from their first second. Then 395 kB stayed behind for each
sentence, so 160 sentences were 64 MB. It filed
[the issue](../development/issues/archived/2026-12-31-constructors-that-take-an-allocator.md).

Two things stood in the way:

- **An object takes memory later.** A context builds its filters and its buffers when a phoneme first
  wants them, a source its tone buffers, a tract its formant slots. An Allocator given to the
  constructor alone would not reach these.
- **naad's constructors only know `alloc()`**: svara pins naad 2.3.6, and a source and a tract are made
  of its noise generator, its LFO and two of its biquads.

## Decision

**What makes an object has a form `..._a(al, ...)` that takes everything from the Allocator `al`.** The
name without `_a` calls it with `default_alloc()`, so `alloc_push` works on it as before. The stdlib,
hisab, naad, shabda, shravan, ghurni and dhvani name theirs so, as `svara_phoneme_event_new_a` has been
named since 3.15.0.

- voices: `svara_voice_new_male_a`, `_female_a`, `_child_a`, `svara_voice_default_a`,
  `svara_seq_voice_clone_a`, `svara_effort_params_a`. The `svara_voice_with_*` change a voice where it
  lies and take nothing. `svara_voice_with_effort` took 64 bytes, and doesn't any more.
- sequences: `svara_sequence_new_a`, `svara_sequence_push_a`, `svara_phoneme_event_with_tone_a`,
  `svara_phoneme_event_copy_a`, `svara_phoneme_events_copy_a`
- what renders: `svara_synthctx_new_a`, `svara_stream_new_a`, `svara_pool_new_a`,
  `svara_pool_with_capacity_a`, `svara_batch_new_a`
- what those are made of: sources, tracts, filters, banks, formants, targets, smoothers, generators,
  nasalizations, and the vec and buffer helpers of `src/error.cyr`

**What an object takes later comes from the same one.** A source, a tract, a context and a batch
renderer keep their Allocator in a new last field, `al`. A pool and a stream use their context's.
`svara_synthctx_prepare`, `svara_seq_xf_room`, a reset to another rate and a batch's output take theirs
from it. Where a source or a tract holds 0 there, `svara_own_al` answers `default_alloc()`: that is what
an object holds whose fields a consumer wrote itself, as prani does.

**A sequence keeps none.** Its struct is its JSON document (`#derive(Serialize)`), and an address has no
place in one. So `svara_sequence_push_a(al, seq, event)` names the Allocator again, as the stdlib's
`vec_push_a` does.

**svara builds naad's three parts itself**, field for field as naad 2.3.6 does
(`_svara_noise_new_a`, `_svara_lfo_new_a`, `_svara_biquad_new_a`). `tests/allocator.tcyr` holds each to
naad's own, word for word, so a naad that adds a field or changes a value fails there when the pin
moves. naad 2.3.9 has such forms. With that pin the copies go.

**A refused allocation is `SVARA_ERR_COMPUTATION`**, and 0 from what makes an event, as
[ADR-0020](0020-a-refused-allocation-is-an-error.md) has it for the names without `_a`.

## Consequences

- **Positive** — a sentence's memory comes back, with threads or without. Eighty sentences on two
  threads at once, each in an arena of its own, are the same samples as alone, and forty more leave no
  byte on the global heap.
- **Positive** — no sample changes, from the old names or from the new ones.
- **Negative** — a second copy of three naad constructors, until the pin moves.
- **Negative** — nothing is freed one by one. A context that grows its buffer leaves the smaller one in
  `al`, and a constructor that is refused half way leaves what it had taken. The memory comes back with
  the reset, so an arena is what this is for.
- **Neutral** — `svara_sequence_push` on a sequence from `svara_sequence_new_a` works, and takes the
  event from `alloc()`.
- **Neutral** — these still take `alloc()`: what renders without a context
  (`svara_phoneme_synthesize*`, `svara_sequence_render`, `svara_sequence_render_planned`), the
  trajectory planner, prosody contours, spectra, and everything that saves, restores or writes JSON. A
  source or tract restored into a context brings its own memory along. What svara keeps in a global
  comes from the freelist, as before.

## Alternatives considered

- **A module-wide "current Allocator", set around a call.** Two threads would share it, which is what
  stops `alloc_push`.
- **An Allocator argument on `svara_synthctx_prepare` and the rest.** The caller would name again what
  the context knows, and a forgotten one would leave a pointer into a reset arena.
- **A field in the sequence, with its codec written by hand.** Four generated functions would be
  svara's to keep, for one argument saved.
- **Every render as well.** They build a source and a tract for each phoneme and drop them. Whoever
  minds the memory renders on a context.
