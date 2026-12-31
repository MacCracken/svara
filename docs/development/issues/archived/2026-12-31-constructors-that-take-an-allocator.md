# Memory that can be given back: constructors that take an Allocator

**Status:** RESOLVED in 3.15.2, 2026-12-31 (see *Resolution* at the end).
**Placement:** 3.15.2.
**Discovered:** 2026-12-31, figures that speak in kiran, in a program with threads.
**Severity:** Medium for a program that runs for hours and has threads.
**Affects:** svara 3.15.1 and all before it.
**Needed by:** kiran 2.0.0. It has a stand-in (`src/mix.cyr`, `_kiran_heap_open`, `UPSTREAM(L33)`, used by `src/speech.cyr` and `src/talk.cyr`).

## Summary

For each sentence that a figure says kiran makes a voice, a sequence and a `svara_synthctx`, and plans the whole sentence. All of it comes from `alloc()`, which keeps everything until the program ends. kiran leads `alloc()` into an arena for that, with `alloc_push`, and gives the arena back when the sentence is over. By the stdlib's design `alloc_push` refuses for good once a program has started a thread, and most games have one from their first second (assets, scripts, the network).

Measured in kiran on 2026-12-31, for each sentence, "Halt! Who goes there?" as well as one of eighteen words:

| | stays behind |
|---|---|
| no thread so far | 0.3 kB, the test's own |
| after the first thread | 395 kB |

160 sentences are 64 MB.

## What would do

`..._a(al, ...)` beside the present names, which would call them with `default_alloc()`, as the stdlib, hisab, shabda 3.6.0, shravan 2.12.8, ghurni 2.8.2 and dhvani 2.12.8 have it. What an object takes later, while it runs, has to come from the same Allocator, and without memory the answer is an error.

kiran calls: `svara_voice_new_male`, `_female` and `_child` and what changes a voice (`svara_voice_with_*`), `svara_sequence_new` and what puts sounds into it, `svara_synthctx_new`, the plan of a sequence, and the step that makes one sound after the other (which has taken no memory since 3.15.1). `src/speech.cyr` has them all.

## Resolution

Repaired in 3.15.2 ([ADR-0021](../../../adr/0021-constructors-take-an-allocator.md)). Everything that kiran
calls for a sentence has the form that was asked for, and so has what these are made of:
`svara_voice_new_male_a`, `_female_a`, `_child_a`, `svara_seq_voice_clone_a`, `svara_sequence_new_a`,
`svara_sequence_push_a`, `svara_synthctx_new_a` and the rest. A context keeps its Allocator, so
`svara_synthctx_prepare`, `svara_seq_xf_room` and every render take from it. The `svara_voice_with_*` take
nothing. A sequence can't keep an Allocator, because it is its own JSON document, so its push takes one.
A refusal is `SVARA_ERR_COMPUTATION`. No sample changes.

`tests/allocator.tcyr` says sentences as kiran does, out of an Allocator whose bytes arrive full of 0x41,
refuses each request in turn, and says forty on each of two threads at once.

What renders without a context, trajectories, contours, spectra, and saving and restoring still take
`alloc()`.
