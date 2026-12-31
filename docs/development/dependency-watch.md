# Dependency Watch

Track upstream dependencies for updates, breaking renames, and compatibility.

> Pins live in `cyrius.cyml`; resolved commits in `cyrius.lock`. This file is the
> *policy* and the *consumption map* — what svara actually calls, so a bump can be
> checked rather than hoped through. Current pins are mirrored in
> [`state.md`](state.md#dependencies).

## Direct dependencies

| Dep | Pin | What svara consumes |
|-----|-----|---------------------|
| [hisab](https://github.com/MacCracken/hisab) | 3.6.0 | `num_fft`, `num_neumaier_sum` (spectral.cyr) · `calc_monotone_cubic_checked` + `HSB_ERR_ALLOC` (glottal.cyr since 3.13.0, for the contours) · `ease_in_out_smooth` (phoneme / trajectory / sequence) |
| [naad](https://github.com/MacCracken/naad) | 2.3.6 | `filter_biquad_process_sample/set_params/reset/compute_coefficients` + `NAAD_FILTER_NOTCH` / `NAAD_FILTER_BANDPASS` (tract.cyr) · `noise_next_sample` + `NOISE_WHITE`, `modulation_lfo_next_value/set_frequency` + `MODULATION_LFO_SINE` + `Lfo_set_depth` (glottal.cyr) · `MODULATION_SH_SEED` + `xorshift32_signed_f32` (`svara_glottal_restart`, which gives the LFO a new one's sample-and-hold state) · the `NoiseGenerator` and `Lfo` accessors (glottal save/restore/restart) · `naad_is_err` (both files) · ⚠ since 3.15.2 **every field** of `NoiseGenerator`, `Lfo` and `BiquadFilter`: svara builds the three itself, because naad 2.3.6 knows no Allocator ([ADR-0021](../adr/0021-constructors-take-an-allocator.md)). The first group of `tests/allocator.tcyr` fails if a new naad adds one or changes a value |
| [goonj](https://github.com/MacCracken/goonj) | 2.4.0 | **nothing directly** — the naad bundle references it, so it must resolve from svara's manifest |

## The stdlib leaf svara calls directly

| Dep | Version | What svara uses |
|-----|-----|---------------------|
| [sakshi](https://github.com/MacCracken/sakshi) | 2.7.1, the leaf cyrius 6.7.24 ships | `src/logging.cyr` — levels, spans, `sakshi_err_at_span`, **only under `-D LOGGING`**. Declared in `[deps].stdlib` since 3.6.4. Through 3.6.3 it was a commit-pinned package that arrived through hisab's `[deps.sakshi]`; hisab 3.4.2 dropped that package, and a consumer that still declares one gets `warning: refusing to overwrite stdlib leaf 'sakshi'` on every build. goonj's sidecar names the leaf too, as its logging backend. |

Pins are chosen to match what the bundles themselves pin — naad 2.3.6 pins hisab
3.6.0 and goonj 2.4.0, and goonj 2.4.0 pins hisab 3.6.0 — so a downstream consumer
(dhvani / hoosh) that bundles svara **and** naad **and** hisab in one flat
namespace gets a coherent set rather than two versions of the same symbol.

## Toolchain

The Cyrius pin in `cyrius.cyml [package].cyrius` is the single source of truth.
CI reads it and hands it to the canonical installer — never hardcode a version in
YAML. Bumping it re-vendors the 50 stdlib files in `lib/` via `cyrius deps`. Nine of
them are `thread` and its companions (`sync`, `mmap`, `thread_local` and the
platform variants), declared since 3.6.5 for `tests/concurrency.tcyr` alone. Nothing
in `src/` or `dist/svara.cyr` creates a thread, so consumers do not need them. The
locks in `src/error.cyr` use `lib/atomic.cyr`, which `alloc` already includes.
`freelist` is declared since 3.15.0 for the scratch that svara keeps in globals, and the
bundle needs it. `hashmap` and `bayan`, for the JSON codecs, are declared since then too.

`cyrius deps` keeps old commit rows in `cyrius.lock` beside the new ones, and leaves
stdlib files the pin no longer declares. Regenerate from clean on a bump, then
compare against the snapshot:

```sh
rm cyrius.lock lib/*.cyr
cyrius deps
cyrius deps --verify
cyrius deps --locked
```

For a matched set, read each sibling's `cyrius` pin with `git show <tag>:cyrius.cyml`.
sakshi follows what hisab declares and what the toolchain bundles, not the newest
tag: 2.5.9 and 2.5.10 also pin 6.7.9, but 6.7.9 bundles 2.5.8. 6.7.24 bundles 2.7.1.

**Measure the consumer floor at each bump.** It is not the pin. Build a from-scratch
consumer of `dist/svara.cyr` on older toolchains and record the first that works.
It is **cyrius 6.7.23** since 3.15.0, and hisab 3.6.0 sets it: on 6.7.22 its `f32`
return types do not compile. On 6.7.23 the consumer builds and runs. It was 6.7.2 from
3.6.4 to 3.14.0.

## The failure mode this file exists to catch

svara's dependencies compile into **one flat namespace**. There is no module
system to disambiguate, so upstream de-collision work arrives as bare renames:

| Release | Rename | Reached svara? |
|---|---|---|
| naad 2.1.1 | `amplitude_to_db` / `db_to_amplitude` → `naad_*` | no |
| naad 2.1.3 | `ERR_*` → `NAAD_ERR_*` | no — svara's codes are `SVARA_ERR_*` |
| naad 2.2.0 | `FILTER_*` → `NAAD_FILTER_*` | **yes** — two call sites in `tract.cyr` |
| naad 2.2.0 | `VOICE_*` → `NAAD_VOICE_*` | no |
| naad 2.2.0 | `lerp` / `rms` / `peak` / `normalize` / `chromagram` / `crossfade_equal_power` → `naad_*` | no |
| naad 2.2.0 | `white_noise_sample`, `U32_MAXF` removed | no |
| hisab 3.4.0 | `calc_monotone_cubic` → `calc_monotone_cubic_checked(…, out)`, one of 27 retired names | **yes** — `prosody.cyr`, in `glottal.cyr` since 3.13.0 |
| naad 2.3.4 | `power_spectrum` → `naad_power_spectrum` (it collided with abaco 2.8.0) | no |
| hisab 3.5.0 | 16 names retired, 23 `public var` constants turned into enum members | no |
| hisab 3.6.0 | `srgb_to_linear`, `linear_to_srgb`, `premultiply_alpha`, `unpremultiply_alpha` → `hisab_*`; its own `f64_fmod` and `f64_copysign` dropped | no |

These break the **build**, which is the good case. The dangerous case is a rename
that silently *agrees* — naad renamed all eight `FILTER_*` constants precisely
because `nidhi` defines `FILTER_LOWPASS..NOTCH` at identical values, so a
flat-namespace collision between two enums that happen to match is invisible until
one side renumbers.

A constructor's failure mode can change with no change to its signature. Through
naad 2.3.3, a refused allocation inside `noise_new`, `modulation_lfo_new` or
`filter_biquad_new` wrote through 0 and stopped inside naad. From 2.3.4 it returns
`NAAD_ERR_ALLOCATION` (-6). svara's glottal source kept those results unchecked,
so the bump turned a stop inside naad into a handle of -6, and the first sample
faulted at `0xfffffffffffffffa`. The suite stayed green, because nothing in it
refused an allocation. `tests/allocrefused.tcyr` does now. Read every changed body
on a used symbol's call tree for a new negative return, not only for moved values.

A return-type change can be just as quiet. hisab 3.0.0 made `num_fft` return a
`Result`, and `if (num_fft(data, n) != 0)` kept compiling, because a `Result` in
comparison position degrades to its tag. Only a single-variable `var r = f()` bind
is a compile error, so find these sites with a grep, not by reading build errors.

A toolchain change can reach past a green suite too. cyrius 6.6.8 made `f64_to`
saturate, and naad and goonj both had guards that only worked because the old
sentinel was negative. Their suites stayed green over the resulting aborts. Compare
values old tree against new, and push NaN, ±inf and out-of-range inputs through the
public entry points, one process per case. Compare the JSON too: a sample sweep
never sees a serialization change, and bayan moves with the toolchain, not with a
pin in `cyrius.cyml`. `scripts/sweep/compare.py <tag>` does all of this on x86_64.

**Run it a second time with `--aarch64`.** On x86_64 the compiler makes `f64_exp` from
the CPU's own x87 instructions, and on aarch64 it calls a function of the stdlib, so a
toolchain can change it there alone. cyrius 6.7.21 did. At 3.15.0 the x86_64 sweep moved
no audio sample, and the aarch64 one moved 7,072, by up to 8.1e-15 of the peak. Do not
write "no output moves" from the first run alone.

A timing gap on a loaded machine is not evidence. Check it with retired
instructions, which do not depend on load. Equal instructions and a small cycle
gap means layout, as at 3.6.1, and a change in instructions means codegen.

## Checking a bump

Before assuming a clean build, diff the used-symbol set against the new bundles.
Get the old and new bundles with `git show <tag>:dist/<dep>.cyr` in `~/Repos/<dep>`,
then extract the top-level names from each:

```sh
cat lib/naad.cyr lib/hisab.cyr lib/goonj.cyr lib/sakshi.cyr \
  | grep -oE '^(public[[:space:]]+|pub[[:space:]]+)?(fn|var|const|struct|enum)[[:space:]]+[A-Za-z_][A-Za-z0-9_]*' \
  | awk '{print $NF}' | sort -u > /tmp/dep-symbols.txt
```

The `public`/`pub` and `enum` forms matter: naad 2.3.4 found that the plain
`^(fn|var|const|struct)` pattern saw 1,673 of hisab's 2,783 top-level names. Add
enum members and the `Type_field` accessors that `#derive(accessors)` generates,
which svara uses on naad's `NoiseGenerator` and `Lfo`.

Intersect that with the identifiers in `src/`, `tests/` and `benches/`, subtract
svara's own definitions, and check every survivor against the *new* bundle. Filter
the result by hand — bare names like `peak` and `rms` show up as matches while
being local variables. Signatures matter too, not just presence, and so does each
used function's **call tree**: at 3.6.4, `filter_biquad_new`'s own body was
unchanged while `filter_biquad_with_gain`, which it calls, gained the new
allocation return.

A replacement can change meaning as well as spelling. The old
`calc_monotone_cubic` returned 0 for a refusal, and svara's handling of that hid a
real 0.0. The new form split the two, and the migration fixed a parity bug, so read
what a replacement returns before renaming the call.

Then run the gate: `cyrius audit` (green as of the 6.7.24 pin), plus the two
things it does **not** cover — `./scripts/check-logging.sh` (it cannot pass `-D`)
and the untracked-deferral count from `cyrlint` over `tests/` and `benches/` (its
lint leg sums warnings only). Both run in CI.

## Security monitoring

- `cyrius deny <source>` validates the dependency set (currently 23 deps, 0 violations).
- `cyrius fuzz` drives the public API since 3.6.3: `tests/svara.fcyr` runs 2,400
  cases in 15 groups, and passes under `--poison` and `--bounds` too. A failing case
  replays alone with `./fz <case>`. Its JSON group keeps to documents a well-formed
  writer can produce, because through cyrius 6.7.18 the derive decoder never returned
  on a vec of structs holding a stray `}` (see `docs/audit/2026-11-07-audit.md`). Each
  JSON case then damages 8 documents byte by byte and decodes only the ones
  `svara_validate_json` accepts. cyrius 6.7.19 fixed the decoder: with that check taken
  out, the target hung at 6.7.18 and ran all 2,400 cases clean at 6.7.24 (2026-12-24).
  `tests/hardening.tcyr` decodes the worst documents on every run.
- The toolchain installer verifies a published SHA256 (CVE-21) and, where present,
  an Ed25519 signature over `SHA256SUMS` (CVE-13). Both CI workflows install
  through it rather than hand-rolling `curl` + `tar`.

## Upgrade policy

- **Patch versions**: auto-merge if the gate passes.
- **Minor versions**: read the CHANGELOG's *BREAKING* / *Migration* sections
  before bumping, then re-run benchmarks (`./scripts/bench-history.sh`) — a minor
  can change floating-point rounding without changing behaviour (naad 2.2.0's
  `fit_polynomial` thin-QR port is the worked example).
- **Major versions**: full review, migration path, and an ADR if svara diverges
  from what the Rust oracle did (tag `3.6.5`, ADR-0011).
