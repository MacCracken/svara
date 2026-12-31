# Security Policy

## Reporting a Vulnerability

1. **Do not** open a public issue.
2. Email security@agnos.org with a description and reproduction steps.
3. Please allow 90 days for a fix before public disclosure.

svara is a **library** with no I/O, network or filesystem access. It turns
untrusted numeric parameters into audio buffers, and it is compiled *into* the
consumer's binary as a source bundle — so there is no load-time trust boundary.
The attack surface, and what is and is not mitigated, is
[`docs/development/threat-model.md`](docs/development/threat-model.md).

## Supported versions

| Version | Supported | Notes |
|---|---|---|
| **3.15.2** | ✅ Yes | current; a program with threads can take back the memory of what it made ([ADR-0021](docs/adr/0021-constructors-take-an-allocator.md)). Changes no output. Needs what 3.15.0 needs |
| 3.15.1 | ✅ Yes | refused memory is an error and no longer the end of the process, below. Changes every voice with a vibrato, which now has the pitch it was asked for ([ADR-0018](docs/adr/0018-the-vibrato-moves-by-whole-periods.md)), and every diphthong on a context ([ADR-0019](docs/adr/0019-a-glide-on-a-context-moves-every-64-samples.md)). Needs what 3.15.0 needs |
| 3.15.0 | ✅ Yes | needs cyrius 6.7.23 or later, with hisab 3.6.0, naad 2.3.6 and goonj 2.4.0. Its scratch no longer lies in memory that the caller takes back, below |
| 3.14.0 | ✅ Yes | for a program that never takes back memory behind `alloc`, below; changes plosives and trills rendered through the context (the stream, pool, batch render and `svara_synthctx_synthesize`), which now match the free path's ([ADR-0017](docs/adr/0017-one-plosive-and-one-trill-for-both-paths.md)) |
| 3.13.0 | ✅ Yes | changes toned events in `sequence_render`, the stream and the batch render, which now voice their tone; untoned output is unchanged ([ADR-0016](docs/adr/0016-honour-tone-in-every-sequence-render.md)) |
| 3.12.0 | ✅ Yes | changes every `render_planned` output and every diphthong, which keep their formants as they move ([ADR-0015](docs/adr/0015-retarget-the-formant-bank-without-resetting-it.md)) |
| 3.11.0 | ✅ Yes | changes every voice on the default Rosenberg pulse, which gains its closing phase ([ADR-0014](docs/adr/0014-the-rosenberg-pulse-and-its-speed-quotient.md)) |
| 3.10.0 | ✅ Yes | changes every vowel and diphthong, which now carry their spectral tilt ([ADR-0013](docs/adr/0013-apply-the-per-vowel-spectral-tilt.md)) |
| 3.9.0 | ✅ Yes | changes output for voices at soft or normal effort, and for any spectral tilt above 0 ([ADR-0012](docs/adr/0012-the-glottal-spectral-tilt-reads-its-units.md)) |
| 3.6.5 – 3.8.8 | ✅ Yes | later releases add the streaming render, speed and smaller renders, and change no output |
| 3.6.4 | ⚠ Upgrade | concurrent renders and a huge finite bandwidth can give silent wrong answers, below |
| 3.6.3 | ⚠ Upgrade | as 3.6.4, and do not link it with naad 2.3.4 or later, below |
| 3.6.0 – 3.6.2 | ⚠ Upgrade | have the defects 3.6.3 fixed, below |
| 3.5.x | ⚠ Limited | for consumers still below cyrius 6.7.2; has the defects 3.6.3 fixed, and there is no backport |
| 3.2 – 3.4 | ⚠ Upgrade | have the defects 3.6.3 fixed, and miss later hardening |
| 3.0 – 3.1.2 | ❌ **No** | five defects reachable through the public API — see below |
| 1.x, 2.x | ❌ No | the Rust line, superseded by the Cyrius port at 3.0.0 |
| 0.1.x | ❌ No | port scaffold |

> The previous version of this file said "1.x: Yes" and listed nothing else. That
> was inherited from the Rust crate and was materially misleading by the time
> 3.1.3 shipped.

## Defect fixed in 3.15.1

**A refused allocation ended the process.** Most of svara's small allocations were not
looked at, and a refused one was written through: a fault at the null page, in a program
that may have had a way to go on. In `svara_synthctx_new` 4 of 33 refusals gave a context
that looked whole and faulted at its first vowel. Reaching it takes an exhausted heap or
arena, not a crafted input. 3.15.1 answers `SVARA_ERR_COMPUTATION`
([ADR-0020](docs/adr/0020-a-refused-allocation-is-an-error.md)), pinned by
`tests/allocrefused.tcyr`. Look at the answer of every constructor.

## Defect fixed in 3.15.0

**svara wrote over memory that the caller had taken back.** The spectral functions and
the prosody contour (past 64 points) keep their working buffers between calls. Through
3.14.0 these came from `alloc`. If the program had routed `alloc` to an arena
(`alloc_push`, cyrius 6.7.19) when a buffer grew and then reset or freed the arena, or
had called `alloc_reset`, svara's next call wrote its scratch over whatever lay there by
then, and reported success. The scratch now comes from the freelist, which neither call
reaches; `tests/scratch.tcyr` pins it. On 3.14.0 or earlier, do not take back memory
behind `alloc` once svara has analysed samples or evaluated a contour of more than 64
points.

## Defects fixed in 3.6.5

Both are silent wrong answers: the call reports success and the samples are wrong.
Neither needs unusual input from a caller that keeps to one thread and to real
bandwidths, which is why 3.6.4 stays supported for such callers.

- **Concurrent renders.** Through 3.6.4, module-level scratch was shared between
  objects, so two threads rendering at once, each on its own context, could read
  each other's formants: 2 to 7 of 4,000 renders came back wrong. 3.6.5 moves the
  scratch into each object or onto the stack, and locks what must stay shared.
  `tests/concurrency.tcyr` pins it. One object used by two threads at once is
  still unsafe, and so is `-D LOGGING` with concurrent renders (sakshi's span
  stack). On 3.6.4 or earlier, serialize every call into svara.
- **A finite bandwidth past `asinh(f64::MAX) × sr / π`**, 9,973,280 Hz at 44.1 kHz,
  passed validation and rendered NaN.
  [ADR-0010](docs/adr/0010-refuse-a-bandwidth-whose-coefficients-overflow.md) refuses
  it, pinned by `tests/hardening.tcyr`.

## 3.6.4 — move svara with naad

From naad 2.3.4, a refused allocation inside `noise_new` or `modulation_lfo_new`
returns an error code instead of stopping inside naad. svara 3.6.3 stored both
results unchecked in `svara_glottal_new`, so **svara 3.6.3 linked against naad 2.3.4
or later** returns a glottal source holding that code as a handle. Its first sample
faults at `0xfffffffffffffffa`, away from the null page where every other refused
allocation in svara stops. Reaching it takes an exhausted heap, not a crafted input.
3.6.4 returns `SVARA_ERR_COMPUTATION` instead, pinned by `tests/allocrefused.tcyr`.
svara 3.6.3 as released pins naad 2.3.3 and is not affected, and no consumer paired
3.6.3 with a newer naad on 2026-11-16.

## Defects fixed in 3.6.3 — upgrade from any earlier 3.x

The 3.6.3 P(-1) sweep ran svara against the compiled Rust oracle for the first time
and injected faults into every render pipeline. It repaired 30 defects. These are the
ones that matter for security. Each is reachable through the public API with no unsafe
usage by the caller, and each is pinned by `tests/hardening.tcyr` or `tests/serde.tcyr`.
The full list is in [`docs/audit/2026-11-07-audit.md`](docs/audit/2026-11-07-audit.md).

| Defect | Effect | Reproducer |
|---|---|---|
| Unbounded slot index | **Wild write** past the formant bank | `svara_formant_bank_update(bank, 9, …)` |
| A batch extended from its own saved state | **Hang**, then a capacity overflow past 2 GiB | `svara_batch_extend(r, svara_batch_save(r))` |
| `restore` given a null state | **SIGSEGV** on the entry meant to validate untrusted documents | `svara_glottal_restore(0)`; 0 is what the decoder returns for a malformed document |
| Parallel vecs of different length | **Process abort** | `svara_trajectory_plan` or `svara_pool_render_batch` with a short durations vec |
| Spectral scratch never freed | **Memory exhaustion**: 8 KB per `svara_spectral_rms_level`, 1.27 GB per hour of metering, then 0.0 returned | a metering loop |
| A refused allocation | **A plausible wrong answer**: 0.0, an empty result, or an f0 of 1.0 | 8 cases under fault injection |
| Caller pointers kept | A later write by the caller **changes the library's object**, and two restores from one state share a queue | `svara_sequence_push`, then change the event |
| An invalid phoneme id | Rendered as a vowel, or counted as voiced | a decoded sequence with id -1 or 101 |

One more needs a call from you. The JSON decoders are generated by the cyrius
compiler, and through cyrius 6.7.18 they **hang** on a stray `}` in a vec of structs and
**read past the end** of an unterminated key. Both happen inside
`*_from_json_str`, before `restore` sees anything. 3.6.3 adds
`svara_validate_json(doc)`, which refuses such documents. **Call it on any text
svara did not write, before decoding.** It is pinned by `tests/hardening.tcyr`. cyrius
6.7.19 fixed both, so a program built with svara 3.15.0's floor has decoders that refuse
these documents themselves; the check still refuses text that svara never writes.

## Known defects in 3.0.0 – 3.1.2 — upgrade if you are on these

An adversarial-input sweep in **3.1.3** found five defects reachable through the
public API with **no unsafe usage by the caller**. They are recorded in
[ADR-0001](docs/adr/0001-signed-index-and-float-conversion-hazards.md) and pinned
by `tests/hardening.tcyr`.

| Defect | Effect | Reproducer |
|---|---|---|
| Unchecked `alloc` failure | **SIGSEGV** — `alloc` returns 0, the next `store64` writes to address 0 | `svara_phoneme_synthesize(VowelA, voice, 44100.0, 6100.0)` |
| Negative spectrum bin | **Process abort** (`vec: index < 0`) ×3 | `svara_spectrum_magnitude_at` / `_band_energy` / `_peak_in_range` with a negative or NaN frequency |
| Inverted NaN range test | **Silent NaN output** — a NaN `f0` was accepted and reported success | `svara_glottal_set_f0(g, NaN)` |
| Error code stored as a pointer | Dereference of a small negative address | `svara_tract_new` with a non-positive or non-finite sample rate |
| Unbounded doubling loop | **Hang** | `svara_next_pow2` past 2³² |

Their root cause is one class: Rust encodes guarantees in its type system that
Cyrius has no equivalent for — saturating `as` casts, unsigned indices, an
aborting allocator, and `panic!` — and the port dropped them silently because the
ported line *looks* correct.

**Measured, not asserted:** 9 of `tests/hardening.tcyr`'s 10 public-API probes
fail against a 3.1.2 checkout (four wrong value, three process abort, one
SIGSEGV, one hang), while the control passes on both sides.

## Later hardening

- **3.2.0** — `#derive(Serialize)` has no skip attribute, so a serialized struct
  may not hold a scratch pointer; one would leak a heap address (an ASLR
  disclosure) into JSON that may cross a trust boundary, and return dangling.
  Enforced by construction, see
  [ADR-0002](docs/adr/0002-serialization-boundary.md).
- **3.3.0** — every state companion's `restore` **validates** its input rather
  than trusting it; a state that has been through JSON is externally-authored
  data.
- **3.5.2** — NaN formant parameters are rejected
  ([ADR-0007](docs/adr/0007-reject-nan-formant-parameters.md)). Previously they
  were accepted for parity with the Rust oracle, and the filter then emitted an
  entire buffer of NaN **having returned success** — a plausible-looking `Ok`,
  which is the hardest failure shape for a caller to notice.
- **3.6.3** — every `restore` also refuses a null state, a missing vec field and an
  out-of-range enum. The library copies what it keeps from a caller. A refused
  allocation that would have produced a plausible answer now ends the process with
  `svara: allocation refused` and exit status 1, as naad and goonj do. Every
  divergence from the oracle is recorded in
  [ADR-0009](docs/adr/0009-what-the-3-6-3-audit-leaves-open.md).

## What svara does not defend against

- **Unbounded `duration` or `sample_rate` from untrusted input.** svara refuses the
  *impossible* (past `SV_MAX_SAMPLES`, ≈101 minutes at 44.1 kHz) but not the merely
  enormous: a 90-minute render is accepted and allocates ~1.9 GB, and a render at
  3e9 Hz runs for more than 40 s. **Bound both yourself.**
  This matters more in Cyrius than it would elsewhere — the bump allocator never
  frees, so memory returns to the OS only at process exit.
- **Untrusted JSON decoded directly.** `restore` validates, but a type decoded with
  its own `_from_json_str`, such as a phoneme sequence or a prosody contour, is not
  checked. A missing key decodes to 0 and faults at first use. Route untrusted
  documents through `svara_validate_json`, then a state companion and `restore`.
- **Decoding without `svara_validate_json` on cyrius 6.7.18 or older**, which means svara
  3.14.0 or older. The `#derive(Serialize)` decoder there loops forever on a vec of
  structs holding a stray `}`, such as `{"formants":[}],"sample_rate":44100.0}`, and
  reads past the end of an unterminated key. Five state companions have a vec of
  structs, and so do the phoneme sequence and the prosody contour. Both defects are
  inside the decode, where svara cannot see them, so a caller that skips the check is
  exposed. cyrius 6.7.19 fixed both. The check refuses valid JSON that svara does not
  write, such as a pretty-printed document.
- **A malicious consumer.** svara is a library in the consumer's address space,
  not a sandbox.
- **Cryptographic use of `SvRng`.** It is PCG32, chosen for reproducibility, and
  drives jitter/shimmer/aspiration noise. Never use it as a source of secrets.

## Supply chain

Dependencies are **entirely git-based** — there is no registry. `cyrius.lock`
pins every dependency to a resolved commit SHA and records a SHA-256 for every
vendored file in `lib/`. The toolchain installs through the upstream
`scripts/install.sh`, which verifies a published SHA-256 (CVE-21) and, where
present, an Ed25519 signature over `SHA256SUMS` (CVE-13). CI runs `cyrius deny`
and asserts the installed toolchain matches the manifest pin.

⚠ **Vendored bundles are compiled as svara's own source**, not linked. A
compromised `lib/*.cyr` is arbitrary code execution in the consumer's process;
the lockfile hashes are what detect tampering.
