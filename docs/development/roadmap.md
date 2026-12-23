# svara — Roadmap

> **What is still to do**, in order. State lives in [`state.md`](state.md), everything
> shipped lives in [`../../CHANGELOG.md`](../../CHANGELOG.md), and the reasons live in
> [`../adr/`](../adr/).
>
> ⛔ marks work blocked outside this repo, with the blocker named. Everything else can
> start today.

**Build and test:** `cyrius deps`, then `cyrius audit` (format, lint, docs, tests,
benchmarks: the gate a change must pass) and `cyrius fuzz`. One suite:
`cyrius test tests/sequence.tcyr`. Details are in
[`../guides/testing.md`](../guides/testing.md), the way to change a hot path is in
[`../benchmarks.md`](../benchmarks.md#changing-a-hot-path), and the rules are in
`CLAUDE.md`.

**What changes the sound needs a decision.** svara keeps the behaviour of its Rust
original unless an ADR says otherwise
([ADR-0011](../adr/0011-retire-rust-old-keep-its-bar.md)). An item marked *decision*
below therefore needs the maintainer's yes, an ADR and a minor release. Agents judge
sound by numbers and write WAV files; listening is the maintainer's.

**The three ways to render**, since most items touch them: *free* is
`svara_sequence_render`; *stream* is `svara_sequence_render_into`, on a context, and
`tests/stream.tcyr` holds it to *free* bit for bit; *planned* is
`svara_sequence_render_planned`, one voice whose formants glide.

Numbers marked 2026-12-22 were measured in scratch copies on a busy machine. They are
lengths and levels, which a busy machine does not change.

## Start here

### 1. Keep the time that crossfades take away — *decision*

**Wrong today.** Speech comes out more than twice as fast as planned.
`svara_sequence_new` sets a transition window of 50 ms, `svara_seq_min_crossfade` makes
that the shortest crossfade, and every crossfade is taken out of the length. Unstressed
consonants last 63 to 90 ms, and 44 to 63 ms in clusters, so with a crossfade at each
end little of them is heard alone. Measured at 48 kHz on 2026-12-22, with shabda turning
the text into events:

| | Planned (sum of `svara_seq_durations`) | Rendered by *free* |
|---|---|---|
| "The birch canoe slid on the smooth planks." | 2896 ms | 1270 ms |
| That and four more Harvard sentences, 42 words | 14.4 s | 6.7 s, or 376 words a minute |

espeak-ng takes 11.2 s for the same five at its default speed. The others are "Glue the
sheet to the dark blue background.", "It is easy to tell the depth of a well.", "These
days a chicken leg is a rare dish." and "Rice is often served in round bowls."

**Approach.** Centre each crossfade on the boundary: render every segment longer by half
a crossfade at each inner end, then overlap. The output then lasts as long as the plan
says, and a phoneme keeps its middle. Making the window smaller is not enough (see
"Looked at and not worth it").

- Compute the crossfade lengths from the lengths before they are extended, or they grow
  with them. Leave the public `svara_seq_crossfade` as it is.
- Plosives place their closure and burst as fractions of the segment, so a longer
  segment moves the burst. Correct for it.
- *Stream* must follow the same plan.

**First step.** A failing test in `tests/sequence.tcyr`: the rendered length equals the
sum of `svara_seq_durations`, within one sample per event. Then change the callers of
`svara_seq_crossfade_len`, which are `svara_seq_join` and `svara_seq_stream`, and the
duration given to `svara_ph_synthesize_nasalized_raw`.

**Done when** that test holds for every sequence in the suite, the five sentences land
between 150 and 220 words a minute, and *stream* equals *free* bit for bit.

**Needs** the maintainer's yes, an ADR that replaces part of
[ADR-0004](../adr/0004-coarticulation-model.md) (it chose the crossfade and never says
that it shortens speech), and a minor. Tell the consumers:

- shabda's speaking rate and vansh's ear, which practises on this speech, have to be
  measured again.
- dhvani (`src/voice_synth.cyr`) gets longer output.
- **hoosh does not inherit the fix.** `src/lib/svara_local.cyr` there has its own copy
  of the plan and the crossfade (`spk_plan_events_a`, `spk_xf_*`), and its tests hold
  that copy equal to svara's, so they will fail. Its roadmap already plans to drop the
  copy for `svara_sequence_render_into`. Change the two together.

**Source.** In a 2019 test a rule-based formant synthesiser gave 6.0 % wrong answers on
word pairs where natural speech gave 2.6 % ([Malisz et
al.](https://people.kth.se/~ghe/pubs/pdf/malisz2019modern.pdf)), so correct timing and
cues have room to matter.

### 2. Turn the hissing consonants down — *decision*

**Wrong today.** Noise is far louder than voice, and no document here says so. Single
phonemes in the default voice, as rms (2026-12-22):

| | *Free* | *Planned* |
|---|---|---|
| Most vowels | 0.0011 to 0.0037 (/u/ 0.0118) | the same range |
| /s/, /ʃ/, /f/, /tʃ/ | 0.033, 0.027, 0.025, 0.024 | 0.172 |
| Difference | 20 to 29 dB for most vowels | about 38 dB |

In three sentences from espeak-ng the hissing parts are 4 to 8 dB *quieter* than the
voiced ones. No published figure for natural /s/ against vowels was found that could be
opened, so espeak-ng is the only yardstick so far. A program that scales speech to its
loudest sample, as vansh does, sets the level by the consonants and makes the vowels
quieter still.

**Approach.** A gain for each kind of noise (friction, bursts, clicks, ejectives), read
by all three paths. Turn the noise down, not the vowels up:
[ADR-0014](../adr/0014-the-rosenberg-pulse-and-its-speed-quotient.md) fixes the loudness
of /a/, and other programs scale by it. Today the gains are constants in the loops of
`src/phoneme.cyr`: 0.6 for voiceless friction and 0.5 for voiced
(`svara_ph_fricative_run`, `svara_ph_affricate_run`), 0.8 for bursts
(`svara_ph_affricate_run`, `svara_ph_plosive_run`), and none for clicks
(`svara_ph_click_run`). In `svara_ph_ejective_run` the burst has none and the release
0.6 or 0.3. `svara_sequence_render_planned` has its own, unfiltered.

**First step.** A test that renders each phoneme alone in each path and prints its rms
against that of /a/. Then the gain table.

**Done when** the test holds /s/, /ʃ/ and /f/ at or below the level of a stressed vowel
in all three paths, and voiced fricatives still have both parts. The exact target is
part of the decision: propose 4 to 8 dB below, as measured in espeak-ng.

**Needs** the maintainer's yes, an ADR and a minor: every render that holds noise
changes. This one does reach hoosh, which renders each phoneme with svara's own
functions. Do it before anybody judges the voice by ear.

### 3. One listening run

Waits for the two above, so that they are not judged for each other's faults. An agent
writes the five sentences to WAV files, before and after each change. The maintainer
listens and says whether they can be understood and what still sounds wrong. **Done
when** the answer is in [`state.md`](state.md).

## After that

### 4. Finish the planned renderer — *decision*

**Wrong today.** Each path has half of what speech needs. *Free* and *stream* filter
their consonants properly, but give each phoneme a new voice source at one fixed pitch,
so formants do not move and two pulse trains overlap out of step. *Planned* has one
source and gliding formants, but its fricatives are plain noise: /s/, /ʃ/ and /f/ all
have their centre at 2014 Hz, against 6104, 4319 and 6224 Hz in *free* (48 kHz,
2026-12-22). Its plosives are silence and then fading noise; the shared plosive and
trill of [ADR-0017](../adr/0017-one-plosive-and-one-trill-for-both-paths.md) went to the
other two. No path takes a pitch line for the whole sentence:
`svara_prosody_from_pattern` builds one, and no renderer uses it.

**Approach**, in two steps that ship apart:

1. **Real consonants in *planned*.** Use the filters the other paths have
   (`svara_ph_fricative_params`, `svara_ph_plosive_run`), held across the segment, at
   the levels that "Turn the hissing consonants down" sets.
2. **A pitch line for the sentence.** Add a new entry that takes an f0 contour over the
   whole sequence and multiplies it with stress and tone. Fill it by [Pierrehumbert's
   rules](https://www.phon.ox.ac.uk/jpierrehumbert/publications/synthesizing_intonation.pdf):
   targets on stressed syllables between a falling top line and base line, 1.0 on the
   last stressed content word, 0.4 and 0.7 in turn before it, a fall of 200 ms after it,
   and sagging parabolas between targets. The paper calls the simple version "quite
   acceptable", but says it sometimes gives a word unnatural weight and that the fixed
   fall caused some oddities. It covers neutral statements only, so the rise of a yes/no
   question needs a rule of its own.

**First step.** Replace the fricative branch of `svara_sequence_render_planned` with the
filtered noise, and test that the centres of /s/ and /ʃ/ differ by more than 1 kHz.

**Done when** one test file shows all of this, and can fail: vowel middles within 10 %
of their formant targets; /s/, /ʃ/ and /f/ with different centres; no jump in f0 at a
voiced boundary; f0 falling over a statement and ending higher than it began in a yes/no
question. For the vowels do not use `svara_spectrum_estimate_formants` on normal speech:
it returns the strongest local peaks, which are harmonics. Smooth the spectrum first, or
render whispered or at a low pitch.

**Needs** the timing fix and the levels, so that the paths are compared at one length
and one level. hoosh streams, and *planned* has no streaming form: add one, or write
down that hoosh is left out. shabda waits for the contour entry, to make questions sound
like questions. Promise little: in the 2019 test above, listeners put the rule-based
synthesiser below every other system.

### 5. Durations by rule — *decision*

**Wrong today.** `svara_phoneme_duration` has one number for each class: 0.12 s for
every vowel, 0.10 s for every fricative. "bead" and "beat" both last 401 ms, and so do
"cab" and "cap". English listeners tell those pairs apart by the length of the vowel.
Nothing is longer at the end of a phrase.

**Approach.** Klatt's formula: duration = minimum + (inherent − minimum) × percent,
where each rule multiplies the percent. [Campbell
1988](https://aclanthology.org/C88-1020.pdf) prints the formula and Klatt's inherent and
minimum values for the English phonemes. Beside them are values fitted to 3,959
syllables from one British reader, which the paper calls an intermediate stage, so take
the original columns. Begin with four rules: longer before a pause, shorter in a
syllable that does not end a phrase, shorter in long words, and vowel length by the
consonant that follows. svara owns the table and the formula. shabda knows words and
phrases, and passes the percent.

**First step.** A table function beside `svara_phoneme_duration` with inherent and
minimum milliseconds for each phoneme. Copy the numbers from the page image: the text
layer was read by machine and may be wrong. Leave the old function as it is.

**Done when** the vowel of "bead" is longer than that of "beat" by the ratio the rule
states, the last syllable before a pause is longer than the same syllable inside a
phrase, and the five sentences stay between 150 and 220 words a minute.

**Needs** the timing fix, or the crossfades swallow the difference. For the factors
start from the worked example in [US
5,592,585](https://patents.google.com/patent/US5592585A/en) (60, 85 and 80 percent).
Another set (1.4 before a pause, 0.85 and 0.8 for the shortenings, 1.6 and 0.7 by the
next consonant) comes from [a UCL course
page](https://www.phon.ucl.ac.uk/courses/spsci/expphon/week2.php) that did not open, so
it is not checked.

### 6. Take two fixes that cyrius has shipped

Both were blocked upstream. svara pins cyrius 6.7.18, and each needs only a newer pin.
The bundled library sources were read on 2026-12-22; nothing was built.

- [ ] **A vec sized up front.** Since 3.8.3 a sample vec adopts the buffer it was
  rendered into, through an Allocator of svara's own (`svara_vec_adopt`). That costs a
  buffer rounded up to a power of two, up to twice its samples, and 56 bytes of
  Allocator and state for each vec. `vec_with_capacity`, `vec_from_buf` and
  `vec_reserve_a` are in `lib/vec.cyr` since cyrius 6.7.21. Drop the Allocator and size
  each buffer to its samples. Do not hand-build a vec header in svara. **Done when**
  `tests/allocbudget.tcyr` holds a smaller budget and every value is the same bits.
- [ ] **The JSON decoder that hung on a stray `}`** in a vec of structs. Fixed in cyrius
  6.7.19. Run the repro of cyrius's issue
  (`2026-11-07-derive-serialize-vec-struct-element-loop-hangs-on-stray-brace.md`)
  against the new pin, and run the fuzz target once with `svara_validate_json`'s check
  removed, to see that the decoder itself holds. Keep the check either way: it refuses
  only text svara never writes.

Since cyrius 6.7.23 a derived accessor also costs the same as a plain load, so read
`benches/history.csv` again after the move.

## Waiting

### 3.x.x — SIMD

Waits for a consumer with a measured shortfall, such as many voices at once. svara
renders about 150 times faster than real time, and nobody has asked for more. It also
waits for "Finish the planned renderer", or it is done twice.

This used to wait on codegen, and that claim is out of date. naad measured a 64-filter
bank going from 10.5 to 3.2 ns per filter with `f64v256_*` in structure-of-arrays form,
3.3×, on cyrius 6.7.18. svara's own prototype bought about 5% through the ptr/value
`f64v4` API, and 3.5.0 then got 6% with no SIMD at all. Measure before planning.

- [ ] **SIMD the formant bank**, structure-of-arrays over `f64v256_*`. naad leaves SIMD
  dispatch to dhvani, so agree that first. Since 3.8.4 the scalar bank keeps one record
  per slot, which suits a scalar loop. A SIMD bank needs four slots' coefficients side
  by side, so it brings its own layout, such as records of four slots, and is measured
  against this one.
- [ ] **Register-resident block SIMD**, holding the 8-slot state in vector registers
  across the sample loop.
- [ ] **FMA and block audit**: `f64v4_fmadd` in the biquad and mix loops, and the
  glottal → tract → formant chain running in blocks.

**Gate:** tolerance-parity `.tcyr` stays green, any AVX2 path is
`simd_has_avx2()`-guarded with a scalar fallback byte-identical to today,
`benches/history.csv` records before and after, and non-AVX2 hosts do not regress.

### Asked for by other repositories

- [ ] **An event constructor that takes an Allocator**, beside
  `svara_phoneme_event_new`. shabda asked for it: it keeps a copy
  (`_shabda_event_new_a`) so that a conversion stays inside the caller's arena. Small;
  waits for the next release that touches `src/sequence.cyr`.
- [ ] **A bundle with the phonemes only.** shabdakosh uses just the `SVARA_PH_*` numbers
  and the phoneme classes, and carries the whole synthesis bundle for them. Waits for
  shabdakosh and its consumers to want smaller programs.
- [ ] **Nasal vowels.** There are no phonemes for them, so shabdakosh's IPA reader drops
  the tilde (`ĩ` reads as `i`). Waits for a program that speaks a language with nasal
  vowels.

### ⛔ Blocked upstream

- [ ] ⛔ **naad's per-sample biquad and noise.** `filter_biquad_process_sample` retires
  about 335 instructions a sample and its block form's loop 195; white
  `noise_next_sample` 240 against 130. svara calls both per sample, inside the tract's
  feedback loop. Rebuilt in a scratch probe the way their block loops are written, they
  left svara's output byte-identical and took the chain to 0.947x its instructions, the
  glottal source to 0.911x. **Blocked on naad
  `docs/development/issues/2026-11-16-per-sample-biquad-and-noise-cost-more-than-their-block-loops.md`**,
  first on naad's roadmap. When it ships, bump naad and sweep. Do not carry svara's own
  copies of naad's functions.
- ⛔ **Codegen.** naad measured 9.5 ns against Rust's 2.8 on the same loop. It is the
  largest single factor left, and it belongs to cyrius.

## Looked at and not worth it

- **Only making the transition window smaller.** At 1 ms the first sentence still loses
  18 % of its time (2376 of 2896 ms), because each crossfade also takes 15 to 45 % of
  the shorter neighbour, and the clicks that the window hides come back.
- **Judging the voice with TTSDS2** ([arXiv
  2506.19441](https://arxiv.org/abs/2506.19441)). It needs several large neural networks
  and real reference speech, and was tested on neural voices only.
- **MCD, STOI or PESQ against another synthesiser.** They need a matching recording, and
  in the TTSDS2 comparison all three agreed poorly with listeners.
- **A small neural voice inside svara.** It breaks the source-filter model
  ([ADR-0003](../adr/0003-source-filter-model.md)) and needs recorded speech and
  weights. If it is ever wanted it is a project of its own.

## Out of scope

- **Moving the core to f32.** Closed by
  [ADR-0008](../adr/0008-the-synthesis-core-stays-f64.md), which says what would reopen
  it.
- **Bit-exact cross-arch transcendental output.** Tolerance parity instead: ganita's
  transcendentals are per-arch. See [`state.md`](state.md).
- **Non-American-English vowel targets.** The Hillenbrand data is US English, and other
  languages and dialects need their own
  ([ADR-0005](../adr/0005-formant-data-source.md)).

## Small corrections to make

- **shabda, not vansh, turns text into phonemes** and sets the speaking rate; vansh is a
  talking program that uses shabda. Wrong in `docs/adr/0006-scope-boundaries.md` (the
  table row and the consumer line), `CLAUDE.md` ("text→phoneme conversion (vansh)"),
  `README.md` ("Consumers"), `docs/development/integration-guide.md` (the consumer
  table) and `docs/architecture/overview.md` ("voice shell TTS/STT").
- `docs/adr/0004-coarticulation-model.md`, "Consequences": say that every crossfade
  shortens the speech, 2896 ms planned to 1270 ms rendered in the first sentence above.
  The ADR for the timing fix can do this by replacing it.
- `docs/development/state.md`, "Next", says that only SIMD and blocked work are left,
  and "vansh has no repo here". Point it at this file. vansh has a repo and uses svara
  3.14.0.
