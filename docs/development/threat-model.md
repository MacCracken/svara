# Threat Model

> Rewritten 2026-08-26 for the Cyrius port. The pre-port version described a Rust
> crate — `cargo deny`, `cargo audit`, a `deny.toml` restricting to crates.io —
> and asserted parameter-validation mitigations that the 3.1.3 audit disproved.
> Both are corrected below. Prerequisite for the v1.0 security audit
> (`docs/audit/`).

## Scope

svara is a **library** that turns untrusted numeric parameters into audio sample
buffers. It performs no I/O, no network access and no filesystem access; the only
resource it consumes is memory, from the process-wide bump allocator.

It is compiled and distributed as `dist/svara.cyr`, a source bundle the consumer
compiles into their own binary. There is no separate trust boundary at load time
— svara's code becomes the consumer's code.

## What changed the model: Cyrius has no type-system safety net

The Rust original leaned on guarantees Cyrius does not have, and the port dropped
them silently because the ported line looks correct. This is documented in full in
[ADR-0001](../adr/0001-signed-index-and-float-conversion-hazards.md); the
security-relevant summary:

- **No bounds checking on raw memory.** `load64` / `store64` take an address.
  `vec_get` / `vec_set` *do* check and abort, so which primitive an index reaches
  determines whether a bad index is a clean crash or silent corruption.
- **`alloc` returns 0 on failure**, it does not abort. An unchecked allocation
  followed by a write is a write to address 0 and upward.
- **`f64_to` saturates to the signed range** (since cyrius 6.6.8): NaN gives 0,
  and out-of-range gives `INT64_MAX` or `INT64_MIN`. Rust's `as usize` gives 0 or
  `MAX`, so a negative value stays negative here and walks past a floor-only guard.
  [*Corrected 3.6.3: this said `f64_to` did not saturate, which stopped being true
  at 6.6.8.*]
- **No unsigned types.** A Rust bounds check written as one `<` test on a `usize`
  is only half a bound in signed `i64`.
- **No panic.** A Rust `.expect()` has no equivalent unless one is written.

## Attack surface

### 1. Parameter injection — *previously overstated*

**Threat**: malformed parameters (NaN, ±inf, extreme or negative values) passed
to the public API cause memory corruption, a process abort, or silently wrong
output.

⚠ **The pre-port version of this document claimed these were mitigated. In 3.1.3
an adversarial sweep found five defects reachable through the public API with no
unsafe usage by the caller** — one SIGSEGV, three process aborts and one silent
NaN. The claim was written for the Rust and inherited without being re-tested.

**Mitigations, as they now actually stand:**

- Every f64 → count/index cast goes through `svara_count_from_f64`, which
  reproduces Rust's saturating `as usize` (NaN/negative → 0; over-range → past
  the cap, which every downstream test rejects).
- Every size-driven allocation goes through `svara_alloc_samples`, which bounds
  the count *before* multiplying, and **every caller checks the 0 return**.
- Index producers saturate at the source — `svara_spectrum_frequency_bin` returns
  a non-negative bin, exactly as Rust's `-> usize` did, so its callers' single
  upper-bound tests are complete bounds again.
- Range rejections are written **positively** (`if (in_range(x) == 0) reject`) so
  NaN falls through to the reject, matching Rust's `!(a..=b).contains(&x)`.
- Constructors that cannot build their object return a negative `SVARA_ERR_*`
  rather than storing an error code where a pointer belongs.
- `restore` on every state companion validates its input: a state that has been
  through JSON is externally-authored data. Since 3.6.3 that includes a null
  state, a missing vec field and an out-of-range enum. An explicit `null` for a
  vec decodes as an empty list, which `restore` cannot tell from `[]` (ADR-0009).
  `restore` cannot defend a decode that never returns. Through cyrius 6.7.18 the derive
  decoder looped forever on a vec of structs holding a stray `}`, and read past an
  unterminated key; 6.7.19 fixed both, and svara's floor is 6.7.23 since 3.15.0.
  `svara_validate_json` (3.6.3) checks the text first and accepts
  only what svara's writer produces. Of 70,000 damaged documents, it accepted
  6,179, and every one decoded with no hang or fault (ADR-0009, Upstream).
- Objects copy what they keep from a caller (3.6.3), so a later write by the
  caller cannot reach them.
- A refused allocation is `SVARA_ERR_COMPUTATION`, from every constructor and every
  render (3.15.1, [ADR-0020](../adr/0020-a-refused-allocation-is-an-error.md)). Through
  3.15.0 most ended the process at the null page, and 4 of the 33 requests of
  `svara_synthctx_new` gave a context that looked whole. `tests/allocrefused.tcyr` refuses
  thousands of requests and gets an error for each. A caller that does not look at the
  answer still faults.
- An object that takes memory later takes it from the Allocator it was made with
  (3.15.2, [ADR-0021](../adr/0021-constructors-take-an-allocator.md)), so nothing of a
  context points into an arena other than its own. `tests/allocator.tcyr` runs every form
  with `_a` out of memory full of stale bytes and finds nothing taken from `alloc`.
- Where a refused allocation would have produced a plausible number, the process
  ends instead (`svara_alloc_refused`, 3.6.3): the measures of a spectrum and
  `svara_prosody_f0_at`.
- A dependency constructor's error code is checked before it becomes a handle.
  From naad 2.3.4, a refused allocation inside `noise_new` or `modulation_lfo_new`
  returns -6 instead of stopping inside naad. Kept unchecked, as 3.6.3 did, that
  handle faulted at `0xfffffffffffffffa`. 3.6.4 reports
  it, and `tests/allocrefused.tcyr` refuses each of those allocations to pin it.
- Renders that share no object can run on threads at once (3.6.5). Through 3.6.4
  module-level scratch was shared, and 2 to 7 of 4,000 concurrent renders came back
  wrong while reporting success. The scratch now lives in each object or on the
  stack, and what must stay shared is locked; `tests/concurrency.tcyr` pins it.
  ⚠ Still not mitigated, and documented in the integration guide: one object used by
  two threads at once, and `-D LOGGING` with concurrent renders, whose spans share
  sakshi's one unlocked stack.
- The scratch that stays shared comes from the stdlib's freelist (3.15.0). Through
  3.14.0 it came from `alloc`, so a caller that had routed `alloc` to an arena
  (`alloc_push`) and then reset the arena, or had called `alloc_reset`, left svara
  writing over memory that was the caller's again; `tests/scratch.tcyr` pins it.
- A finite bandwidth whose coefficients overflow is refused (3.6.5,
  [ADR-0010](../adr/0010-refuse-a-bandwidth-whose-coefficients-overflow.md)); it
  rendered NaN from a call that returned success.

**Verification, not assertion**: `tests/hardening.tcyr` pins every instance.
Its discrimination is measured — 9 of 10 public-API probes fail against a 3.1.2
checkout (4 wrong value, 3 process abort, 1 SIGSEGV, 1 hang) while the control
passes on both sides. Re-measure when the group is extended.

**That residual is closed as of 3.5.2.** `svara_formant_validate` used to accept
a NaN formant frequency — parity with Rust, but the filter then emitted a whole
buffer of NaN having returned success, which is the worst failure shape svara
has: not a crash, but a plausible-looking `Ok`. It is now rejected under
[ADR-0007](../adr/0007-reject-nan-formant-parameters.md), a deliberate
divergence from the oracle. **Every NaN rejection in the codebase is written
positively, with no exceptions.**

### 2. Resource exhaustion

**Threat**: a large duration or sample count consumes excessive memory or CPU.

**This is the sharpest remaining risk, because Cyrius's bump allocator never
frees.** Memory is released only at process exit. A leak in a loop is unbounded
growth, not a slow drift.

**Mitigations:**

- `SV_MAX_SAMPLES` (`ALLOC_MAX / 8` = 268,435,456 f64 ≈ 101 minutes at 44.1 kHz)
  caps any single sample buffer. Past it the call returns
  `SVARA_ERR_COMPUTATION` rather than dereferencing a null.
- `svara_tract_synthesize_into` and the `_into` family take caller-owned buffers,
  so the caller controls the size.
- The per-sample synthesis path allocates **nothing**. 3.1.3 removed 1,121 bytes
  per output sample from `svara_sequence_render_planned` (a minute of speech
  needed ~3 GB it could never release); `tests/allocbudget.tcyr` pins the budget
  as marginal arena bytes per sample, with controls proving the measurement is
  real.
- No recursion, so no stack-overflow path.

⚠ **A caller must still bound `duration` from untrusted input.** svara refuses
the impossible, not the merely enormous: a 90-minute render is accepted and will
allocate ~1.9 GB.

### 3. Information disclosure

**Threat A — PRNG state via serialization.** `SvRng` and the state companions
carry PCG32 state. **Assessment: low.** The PRNG is not cryptographic and drives
jitter/shimmer/aspiration noise, all audible by design. There are no secrets in
it. Restoring a saved state deliberately resumes the same draw sequence — that is
the feature.

**Threat B — heap addresses via serialization.** `#derive(Serialize)` has **no
skip attribute**, so every field of a serialized struct is emitted. A raw pointer
in such a struct would leak a heap address (an ASLR disclosure) into JSON that
may cross a trust boundary, and would return dangling.

**Mitigation**: a serialized struct may not hold a scratch buffer — the rule is
stated in [ADR-0002](../adr/0002-serialization-boundary.md) and enforced by
construction: `SvProsodyContour`'s interpolation scratch moved to module level in
3.2.0 for exactly this reason, and the engine types reach JSON only through flat
state companions that contain no pointers.

**Threat C — memory reuse.** `alloc_reset` scrubs the reused span of the first
chunk before rewinding, so a later allocation cannot read the prior occupant's
bytes. svara never calls it; a consumer that does inherits that behaviour from
the stdlib.

### 4. Supply chain

**Threat**: a compromised dependency introduces malicious code. svara's
dependencies are **entirely git-based** — there is no registry — so the integrity
story rests on the toolchain installer and the lockfile.

**Mitigations:**

- `cyrius deny src/main.cyr` validates the dependency set in CI (currently 23
  deps, 0 violations).
- `cyrius.lock` pins every dependency to a **resolved commit SHA**, not just a
  tag, and records a SHA-256 for every vendored file in `lib/`.
- The toolchain is installed through the upstream `scripts/install.sh`, which
  verifies a published SHA-256 (**CVE-21**) and, where present, an Ed25519
  signature over `SHA256SUMS` (**CVE-13**). Both CI workflows use it; neither
  hand-rolls `curl` + `tar`.
- CI asserts the installed toolchain equals the manifest pin before resolving
  deps, so a substituted toolchain fails loudly rather than surfacing as an
  unrelated error downstream.
- 4 direct/transitive git dependencies (hisab, naad, goonj, sakshi), all
  first-party, all pinned to released tags that match what those bundles
  themselves pin.

⚠ **Vendored dependency bundles are compiled as svara's own source.** `lib/*.cyr`
is not a linked artifact — it is concatenated into the build. A compromised
bundle is arbitrary code execution in the consumer's process. The lockfile
hashes are what detect tampering after resolution; `cyrius deps` re-verifies.

### 5. Foreign handles

svara holds naad's `BiquadFilter`, `NoiseGenerator` and `Lfo` by handle. A filter's
state never leaves naad: svara neither reads nor serializes it. The noise generator
and the LFO are read and written through their derived accessors since 3.3.2: a saved
glottal state carries the noise generator's PRNG cell and the LFO's phase, its
sample-and-hold value and its PRNG cell, so a restore goes on with the same streams
(ADR-0002). Each is a plain number that svara writes into the cell or field it came
from. No handle and no pointer into naad reaches the JSON.

## Trust boundaries

| | Trust | Note |
|---|---|---|
| Public API parameters (`f0`, `duration`, `sample_rate`, formants, nasalization) | **Untrusted** | validated per §1 |
| JSON text from outside svara | **Untrusted** | `svara_validate_json` before any decode; the generated decoder can hang or overread on what it refuses ([ADR-0009](../adr/0009-what-the-3-6-3-audit-leaves-open.md)) |
| Decoded state (any `*State`, then `restore`) | **Untrusted** | `restore` validates rather than trusts |
| A configuration type decoded directly (`SvPhonemeSequence_from_json_str`, …) | **Out of contract** | not validated; a missing key decodes to 0 ([ADR-0009](../adr/0009-what-the-3-6-3-audit-leaves-open.md)) |
| Caller-supplied buffers (`*_into`) | **Untrusted size** | the caller owns and bounds them |
| Internal module boundaries, private helpers | Trusted | single-namespace library, no isolation available |
| hisab / naad / goonj / sakshi bundles | **Trusted by construction** | compiled as svara's own source; see §4 |

## Non-goals

- **Cryptographic randomness.** `SvRng` is PCG32, chosen for reproducibility.
  Never use it as a source of secrets.
- **Constant-time execution.** Synthesis timing depends on parameters. svara
  processes no secrets, so there is nothing to leak by timing.
- **Sandboxing a malicious consumer.** svara is a library in the consumer's
  address space, not a boundary.
