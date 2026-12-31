# svara

**svara** (Sanskrit: स्वर — voice / tone / musical note) — Formant and vocal synthesis for Cyrius.

Complete formant-based vocal synthesis pipeline: dual glottal source models (Rosenberg B + LF),
a parallel formant filter bank, a 101-phoneme inventory, prosodic control, look-ahead coarticulation,
and spectral analysis. Built on [hisab](https://github.com/MacCracken/hisab) for math and
[naad](https://github.com/MacCracken/naad) for DSP primitives.

Cyrius port of an 8,785-line Rust library. The Rust was the parity oracle until 3.7.0 and is
readable at tag `3.6.5` ([ADR-0011](docs/adr/0011-retire-rust-old-keep-its-bar.md)). See
[`docs/development/state.md`](docs/development/state.md) for current state.

## Features

- **Dual glottal models**: Rosenberg B polynomial + Liljencrants-Fant (LF) with Rd voice quality
  parameter, plus whisper (noise-only) and creaky (irregular LF) variants
- **Formant filter**: a parallel bandpass biquad bank, fixed `SVARA_MAX_FORMANTS = 8` slots of one
  record each, svara's own topology (not naad's `BiquadFilter`)
- **101 phonemes**: 22 vowels, 5 diphthongs, 10 plosives, 22 fricatives, 8 affricates, 6 nasals,
  7 approximants/laterals, 3 trills, 3 taps/flaps, 5 clicks, 5 ejectives, 3 implosives, glottal
  stop, silence — `SVARA_PH_*` constants `0..100`, in Rust variant order
- **Hillenbrand formant data**: per-vowel frequencies and bandwidths from Hillenbrand et al. (1995)
- **Vocal tract**: parallel formant bank + nasal coupling (place-dependent) + subglottal resonance
  + lip radiation + source-filter interaction + DC blocking + gain normalization
- **Prosody**: monotone cubic f0 contours, 4 intonation patterns, 9 tones, stress, Catmull-Rom
  trajectory interpolation
- **Coarticulation**: look-ahead onset, sigmoid crossfades, per-phoneme resistance coefficients
  (Recasens DAC), F2 locus equations
- **Voice profiles**: male/female/child presets with f0-dependent bandwidth scaling, vibrato, and
  builders; a whisper..shout vocal-effort continuum
- **Spectral analysis**: FFT-based spectrum, formant estimation, band energy, compensated RMS
- **LOD**: Full / Reduced / Minimal quality levels that skip pipeline stages for background voices
- **Performance**: ~150× real-time at 44.1 kHz on one core, f64 end-to-end — see
  [`docs/benchmarks.md`](docs/benchmarks.md)

## Quick Start

The Cyrius surface is prefixed free functions — `svara_*` functions, `SVARA_*` constants,
`SV_*` internal literals, `Sv*` struct types — so the svara bundle coexists with naad's in
Cyrius's flat namespace. Handles are opaque pointers passed as the first argument; struct fields
are reached through `#derive(accessors)` pairs (`SvVoiceProfile_base_f0` /
`SvVoiceProfile_set_base_f0`). Fallible calls return a negative `SVARA_ERR_*` code rather than a
`Result` — test with `svara_is_err`, name with `svara_err_name`.

```cyrius
include "lib/hashmap.cyr"
include "lib/bayan.cyr"
include "dist/svara.cyr"

fn main() {
    alloc_init();

    # A male voice profile; builders mutate and return the profile.
    var voice = svara_voice_with_breathiness(svara_voice_new_male(), 0.03);
    var sr = f64_from(44100);

    # One phoneme -> a vec<f64> of samples, or a negative SVARA_ERR_*.
    var pcm = svara_phoneme_synthesize(SVARA_PH_VOWEL_A, voice, sr, 0.5);
    if (svara_is_err(pcm) == 1) {
        println(svara_err_name(pcm));
        return 1;
    }
    println_int(vec_len(pcm));   # 22050

    # A sequence -> coarticulated speech.
    var seq = svara_sequence_new();
    svara_sequence_push(seq, svara_phoneme_event_new(SVARA_PH_VOWEL_A, 0.15, SVARA_STRESS_PRIMARY));
    svara_sequence_push(seq, svara_phoneme_event_new(SVARA_PH_NASAL_N, 0.08, SVARA_STRESS_UNSTRESSED));
    svara_sequence_push(seq, svara_phoneme_event_new(SVARA_PH_VOWEL_I, 0.15, SVARA_STRESS_SECONDARY));
    var audio = svara_sequence_render(seq, voice, sr);
    if (svara_is_err(audio) == 1) {
        println(svara_err_name(audio));
        return 1;
    }
    println_int(vec_len(audio));
    return 0;
}

var r = main();
syscall(SYS_EXIT, r);
```

For real-time use, `svara_synthctx_*` (a reusable tract + glottal + scratch buffer) and
`svara_pool_*` avoid the per-note allocation the free `svara_phoneme_synthesize` path pays;
`svara_tract_synthesize_into` renders into a caller-owned buffer. A server streams a sequence with
`svara_sequence_stream`, at any speed and until its sink says stop, and makes the context as new for
the next request with `svara_synthctx_reset`. A game makes one sound for each `svara_stream_next`,
between two frames, and the stream has taken all its memory beforehand
([integration guide](docs/development/integration-guide.md#real-time-streaming)).

## Building

```sh
cyrius deps                              # resolve dependencies into lib/
cyrius build src/main.cyr build/svara    # compile the smoke entry
cyrius audit                             # the gate: fmt · lint · docs · tests · bench
./scripts/check-logging.sh               # the -D LOGGING gate: builds + passes both ways
```

Five runnable programs live in [`examples/`](examples/) — start with
[`examples/streaming.cyr`](examples/streaming.cyr) if you are writing an audio callback.

`src/main.cyr` is a smoke entry that links every module and exercises the pipeline end to end —
it is not the consumption path. Consumers pull the distlib bundle instead.

## Consuming svara

svara ships as a **distlib bundle**: `cyrius distlib` concatenates the `[lib] modules` listed in
`cyrius.cyml` — in dependency order, each self-contained, no `include` lines — into
[`dist/svara.cyr`](dist/svara.cyr), with [`dist/svara.deps`](dist/svara.deps) as a sidecar naming
the stdlib leaves the fold requires. This is how dhvani, hoosh, shabda, prani and vansh consume svara.

A consumer declares svara alongside the deps the bundle resolves against — the bundle does not
carry them:

```toml
[deps.svara]
git = "https://github.com/MacCracken/svara.git"
tag = "3.15.1"
modules = ["dist/svara.cyr"]

# svara's bundle references these; they resolve from the CONSUMER's manifest.
[deps.hisab]
git = "https://github.com/MacCracken/hisab.git"
tag = "3.6.0"
modules = ["dist/hisab.cyr"]

[deps.naad]
git = "https://github.com/MacCracken/naad.git"
tag = "2.3.6"
modules = ["dist/naad.cyr"]

[deps.goonj]
git = "https://github.com/MacCracken/goonj.git"
tag = "2.4.0"
modules = ["dist/goonj.cyr"]
```

Pin exactly these tags: naad 2.3.6 itself pins hisab 3.6.0 and goonj 2.4.0, so a consumer that
bundles svara *and* naad *and* hisab in one flat namespace gets a coherent symbol set rather than
two versions of the same name. The bundle needs **cyrius 6.7.23 or later**, because hisab 3.6.0
does, and anything older fails at compile time. sakshi is a stdlib leaf: list `"sakshi"` in `[deps].stdlib` if you need it, and
do not declare a `[deps.sakshi]` package, which draws a warning on every build since hisab 3.4.2.

`dist/svara.cyr` names what it needs in its own `# Requires` block, so a consumer gets `freelist`,
`bayan` and the `#derive(Serialize)` JSON codecs without including anything by hand.

## Dependencies

svara has no crates.io dependencies — everything is a Cyrius git dependency pinned by tag in
`cyrius.cyml`. See [`docs/development/dependency-watch.md`](docs/development/dependency-watch.md)
for the full consumption map and the flat-namespace rename hazard.

| Dep | Pin | What svara uses |
|---|---|---|
| [hisab](https://github.com/MacCracken/hisab) | `3.6.0` | `num_fft` + `num_neumaier_sum` (spectral), `calc_monotone_cubic_checked` (glottal, for the contours), `ease_in_out_smooth` (phoneme / trajectory / sequence) |
| [naad](https://github.com/MacCracken/naad) | `2.3.6` | biquads + `NAAD_FILTER_NOTCH`/`_BANDPASS` (tract), noise + LFO (glottal) |
| [goonj](https://github.com/MacCracken/goonj) | `2.4.0` | nothing directly — the naad bundle references it, so it must resolve |
| [sakshi](https://github.com/MacCracken/sakshi) | `2.7.1`, stdlib leaf | structured logging under `-D LOGGING` (`src/logging.cyr`); also goonj's logging backend |

**No feature flags**, but one compile-time switch. Cyrius has no feature system, and the port
collapsed the Rust CFG split: svara carries only the naad-backend path (naad's biquad / noise /
LFO), with no internal fallback. The Rust's `logging` feature survives as **`-D LOGGING`**, which
routes tracing through sakshi — off by default and compiled out entirely when off. `SVARA_LOG`
picks the level; only the six coarse entry points are instrumented, never per-sample.

```sh
cyrius build -D LOGGING src/main.cyr build/svara && SVARA_LOG=debug ./build/svara
```

## Architecture

```
GlottalSource (Rosenberg/LF) → VocalTract → Output
   svara_glottal_*                │  svara_tract_*
                    ┌─────────────┼──────────────┐
                    │             │              │
              FormantFilter   Nasal         Lip Radiation
              (biquad bank,   Coupling       + Subglottal
               8 slots)       (place-dep)    + Interaction
              svara_formant_*
```

More in [`docs/architecture/`](docs/architecture/) and the ADRs under [`docs/adr/`](docs/adr/).

## Performance

A full glottal → tract per-sample chain runs **≈ 0.15 µs/sample** on x86_64 — roughly
**150× real-time at 44.1 kHz on one core**, measured end to end rather than derived (3.8.8;
3.8.2 measured 0.18 µs). 3.15.0 retires 0.51x of 3.14.0's instructions for the chain and takes
0.48x of its cycles; the time was not measured again. Per-unit at 3.8.8: glottal ~43 ns, formant
bank ~73 ns, tract ~114 ns per sample.

⚠ Those three do not add up to the chain: `tract process_sample` **already includes** the formant
bank. Summing them double-counts it, which is how this figure was computed until 3.5.3 — it
understated svara by ~1.6×.

Cyrius emits **scalar** code; there is no auto-vectorization. A bit-identical `f64v4` (AVX2)
version of the formant bank was prototyped in 3.1.0 and **reverted** — it passed tolerance but
bought only ~5%, because the loop is memory-bound (the SOA state shuffle), not compute-bound.
A same-machine head-to-head against the Rust oracle puts the per-DSP-unit gap at 10–38×; the
diphthong render is the exception, where 3.1.0's control-rate coefficient updates (5.42 ms →
0.94 ms) made Cyrius *faster* than Rust, which still re-solves per sample.

Numbers and method: [`docs/benchmarks.md`](docs/benchmarks.md); head-to-head:
[`docs/benchmarks-rust-v-cyrius.md`](docs/benchmarks-rust-v-cyrius.md); remaining work:
[`docs/development/roadmap.md`](docs/development/roadmap.md).

## Consumers

- **dhvani** — AGNOS audio engine (mixing / effects / playback); pulls `dist/svara.cyr`
- **shabda** — turns text into phoneme events, sets the speaking rate, and renders with
  `svara_sequence_render`; **shabdakosh**, its dictionary, uses the phoneme numbers
- **hoosh** — speech for its HTTP server, on the context path
- **prani** — creature voices, on the glottal source and the tract
- **vansh** — a talking program: it speaks through shabda, in svara's voices

[`docs/development/state.md`](docs/development/state.md#consumers) has the version each one pins.

Sibling projects that svara does *not* depend on are served through the dependency-free bridge
functions in `src/bridge.cyr` — 19 scalar maps turning **bhava** affect, **shabda** speech rate,
**prani** creature body size/age, **goonj** acoustics and **badal** weather into svara synthesis
parameters. See [ADR-0006](docs/adr/0006-scope-boundaries.md) for the boundaries.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

GPL-3.0-only
