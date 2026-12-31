# A stream that returns after each sound; and what kiran found on "Keep the time" and "Turn the hissing consonants down"

**Status:** sections 1 and 4 RESOLVED in 3.15.1, 2026-12-30 (see *Resolution* at the end). Sections 2 and 3 are
open: they are what items 1 and 2 of the [roadmap](../roadmap.md) wait for the maintainer with.
**Placement:** unpinned. It touches items 1 and 2 of the roadmap ("Start here"), which wait for the maintainer.
**Discovered:** 2026-12-30, letting figures speak in kiran (phase 7.3).
**Severity:** Medium. kiran has a stand-in (`src/speech.cyr`, `UPSTREAM(L40)` and `UPSTREAM(L42)`).
**Affects:** svara 3.15.0 (tag `3.15.0`, also `main`).
**Needed by:** kiran 2.0.0.

## 1. One sound at a time

`svara_sequence_stream` calls its sink for each sound, but it only returns at the end of the sentence. A sentence of 3.4 s takes some 28 ms, and a game has 16 ms for a frame. So kiran keeps a copy of the loop in `svara_seq_stream_at`, with its state in a struct, and makes one sound whenever the mixer is about to need it. hoosh has kept such a copy as well.

A `svara_stream_new(seq, voice, ctx, speed)` and a `svara_stream_next(stream, sink, user)`, which makes one sound and returns 1, or 0 at the end, would do. `svara_sequence_stream` would be a loop around it.

## 2. For "Keep the time that crossfades take away"

kiran's copy does what that item proposes, and it works: each segment is made longer by half a crossfade at each inner end. "The birch canoe slid on the smooth planks." then takes as long as `svara_seq_duration_at` says, to one frame per sound, which is some 190 words a minute. What came up:

- The crossfade has to stay **shorter than the shorter of its two sounds** as they were planned. `svara_seq_xf_segment` fades a segment out only if it is longer than its two crossfades together, and the floor of 50 ms is longer than many consonants in a cluster.
- With that cap the floor can stay.
- Plosives were left as they are. With crossfades of the same length on both sides the burst stays in its place.

## 3. For "Turn the hissing consonants down"

The item says that no published figure was found for how loud consonants are. There is one: **Harvey Fletcher, *Speech and Hearing* (1929), table X on page 74**, "Relative Phonetic Powers of the Fundamental Speech Sounds as Produced by an Average Speaker". The scan is at archive.org, `in.ernet.dli.2015.163867`. As power, 1 for the *th* of *thin*:

| | | | | | | | |
|---|---|---|---|---|---|---|---|
| ɔ (*talk*) | 680 | ɑ (*top*) | 600 | ʌ (*ton*) | 510 | æ (*tap*) | 490 |
| oʊ (*tone*) | 470 | ʊ (*took*) | 460 | eɪ (*tape*) | 370 | ɛ (*ten*) | 350 |
| u (*tool*) | 310 | ɪ (*tip*) | 260 | i (*team*) | 220 | r | 210 |
| l | 100 | ʃ | 80 | ŋ | 73 | m | 52 |
| tʃ | 42 | n | 36 | dʒ | 23 | ʒ | 20 |
| z, s | 16 | t, g | 15 | k | 13 | v | 12 |
| ð | 11 | b, d | 7 | p | 6 | f | 5 |

So /s/ is 16 dB below /ɔ/ and 11 dB below /i/. The same page: a diphthong has about the power of its two vowels, and a vowel in a stressed syllable three or four times that of one in an unstressed one. kiran brings each sound to these by its RMS, which also evens out the vowels: /u/ comes out of svara 10 to 20 dB louder than the others.

## 4. Memory

svara ends or crashes when a small allocation is refused (`svara_synthctx_new` writes to what `alloc` gave without a look; ADR-0009). In a game that is the end of the game. kiran opens an arena that is large enough for all of it first, and doesn't speak when it gets none. A constructor that answers with an error would make that unnecessary. prani waits for the same (its roadmap, "svara's own allocations stop at the null page").

## Resolution of sections 1 and 4 (3.15.1)

**1.** `svara_stream_new(seq, voice, ctx, speed)` and `svara_stream_next(stream, sink, user)`, as proposed: 1 for
each sound, 0 at the end, or what ended it. `svara_sequence_stream` and `svara_sequence_render_into` are loops
around it, and `tests/stream.tcyr` holds all three to the same samples, bit for bit. Beside them
`svara_stream_begin`, for a stream in storage of the caller's, and `svara_stream_total`, `svara_stream_passed` and
`svara_stream_block`. The longest single call of a stream of 32 sounds takes 1.1 ms.

**4.** Every constructor and every render answers `SVARA_ERR_COMPUTATION` for refused memory
([ADR-0020](../../adr/0020-a-refused-allocation-is-an-error.md), in place of ADR-0009's PH-3). A stream takes all
its memory in `svara_stream_new`, and `svara_stream_next` allocates nothing. A loop of one's own gets the same from
`svara_synthctx_prepare(ctx, phoneme, voice, n, tone)`, called for each sound beforehand.
