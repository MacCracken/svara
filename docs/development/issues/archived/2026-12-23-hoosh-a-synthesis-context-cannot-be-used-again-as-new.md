# A synthesis context cannot be used again as if it were new, so a server keeps 5,440 bytes for each request — RESOLVED

**Filed:** 2026-12-23
**Reporter:** hoosh 2.15.5
**Severity:** Low.
**Where:** `svara_synthctx_new` (`src/phoneme.cyr:1446`), and `svara_seq_stream` (`src/sequence.cyr:512`) for the second part
**Affects:** svara 3.14.0
**Status:** RESOLVED in 3.15.0, both parts (see *Resolution* at the end).

`POST /v1/audio/speech` in hoosh builds one context for each request. With its tract, glottal source, targets and the filters it makes on first use, that is
5,440 bytes, whatever the length of the text, on an allocator that never frees. It is what is left: 3.6.5 and 3.8.0 took away what grew with the text
([`2026-11-11-a-server-render-keeps-what-each-phoneme-allocates.md`](2026-11-11-a-server-render-keeps-what-each-phoneme-allocates.md)).

A context that has rendered holds the state of its filters, its noise and its glottal source, so the next request's speech would not be what a new one
gives. `svara_synthctx_restore` is no way round it: it builds a new context (`:1641`).

**Asked:** one of the two:

- `svara_synthctx_reset(self, voice, sample_rate)`, after which the context gives sample for sample what a new one would. hoosh would keep one for each
  worker.
- `svara_synthctx_new_a(a, voice, sample_rate)`, with everything the context allocates later taken from `a` too.

## Beside it: a sink that can stop the rendering

`svara_sequence_render_into` ignores what its sink answers, as its header says. A server whose client has gone would render the rest for nobody, so hoosh still
carries its own copy of the loop (`spk_render_with`, `src/lib/svara_local.cyr`), which stops, and which also takes a `speed`. If the sink's answer could end
the rendering, and a speed could be given, the copy would go.

## Resolution

**3.15.0, 2026-12-24.** The first of the two forms asked for, and both of the points beside it.

- **`svara_synthctx_reset(ctx, voice, sample_rate)`** puts a context where `svara_synthctx_new(voice, sample_rate)` starts one. At the sample rate the
  context already has it allocates nothing: 1,000 resets, each followed by a six-phoneme stream, kept 0 bytes. At another rate it builds a new source and
  tract, about 2.3 KB, so a server that renders at several rates keeps one context for each. It returns what `svara_synthctx_new` returns for a voice or a
  rate it refuses, and the context is then as it was.
- **`svara_sequence_stream(seq, voice, ctx, speed, sink, user)`** is `svara_sequence_render_into` at a speed. A negative answer from the sink ends it with
  `SVARA_ERR_STOPPED`, and nothing after that block is synthesized. The speed divides each event's duration and the transition window. At 1.0 the samples are
  `svara_sequence_render_into`'s, bit for bit. `svara_sequence_render_into` still ignores what its sink answers, so no caller of it changes.

`tests/reset.tcyr` compares a used and reset context with a new one: every field that a render can read, down to naad's generators and filters, and then the
samples of all 101 phonemes in a row. `tests/stream.tcyr` holds the stream at five speeds to a reference that builds the plan another way.

**Not built:** `svara_synthctx_new_a`. One of the two was asked for. In hoosh, one context for each worker, reset before each request, takes the place of
the one it builds for each request, and the stream takes the place of `spk_render_with`.
