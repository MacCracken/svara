# Architecture Decision Records

Decisions about svara — what we chose, the context, and the consequences we accept. Use these when a future reader would reasonably ask *"why did we do it this way?"*

## Conventions

- **Filename**: `NNNN-kebab-case-title.md`, zero-padded to four digits. Never renumber.
- **One decision per ADR.** If a decision supersedes a prior one, add a new ADR and set the old one's status to `Superseded by NNNN`.
- **Status lifecycle**: `Proposed` → `Accepted` → (optionally) `Superseded` or `Deprecated`.
- Use [`template.md`](template.md) as the starting point.

## ADR vs. architecture note vs. guide

| Kind | Lives in | Answers |
|---|---|---|
| ADR | `docs/adr/` | *Why did we choose X over Y?* |
| Architecture note | `docs/architecture/` | *What non-obvious constraint is true about the code?* |
| Guide | `docs/guides/` | *How do I do X?* |

## Index

| ADR | Title | Status |
|---|---|---|
| [0001](0001-signed-index-and-float-conversion-hazards.md) | Signed-index and float-conversion hazards inherited from the Rust port | Accepted |
| [0002](0002-serialization-boundary.md) | Where serialization stops | Accepted |
| [0003](0003-source-filter-model.md) | Source-filter model choice | Accepted |
| [0004](0004-coarticulation-model.md) | Coarticulation model | Accepted |
| [0005](0005-formant-data-source.md) | Formant data source | Accepted |
| [0006](0006-scope-boundaries.md) | Scope boundaries | Accepted |
| [0007](0007-reject-nan-formant-parameters.md) | Reject NaN formant parameters, diverging from the oracle | Accepted |
| [0008](0008-the-synthesis-core-stays-f64.md) | The synthesis core stays f64 | Accepted |
| [0009](0009-what-the-3-6-3-audit-leaves-open.md) | What the 3.6.3 audit leaves open | Accepted |
| [0010](0010-refuse-a-bandwidth-whose-coefficients-overflow.md) | Refuse a bandwidth whose coefficients overflow | Accepted |
| [0011](0011-retire-rust-old-keep-its-bar.md) | Retire `rust-old/`, and keep its bar | Accepted |
| [0012](0012-the-glottal-spectral-tilt-reads-its-units.md) | What the glottal spectral tilt's value means | Accepted |
| [0013](0013-apply-the-per-vowel-spectral-tilt.md) | Whether, where and how to apply the per-vowel spectral tilt | Accepted |
| [0014](0014-the-rosenberg-pulse-and-its-speed-quotient.md) | The Rosenberg pulse and its speed quotient | Accepted |
| [0015](0015-retarget-the-formant-bank-without-resetting-it.md) | Retarget the formant bank without resetting it | Accepted |
| [0016](0016-honour-tone-in-every-sequence-render.md) | Honour tone in every sequence render | Accepted |
| [0017](0017-one-plosive-and-one-trill-for-both-paths.md) | One plosive and one trill for both synthesis paths | Accepted |
| [0018](0018-the-vibrato-moves-by-whole-periods.md) | The vibrato moves by whole periods, around the f0 asked for | Accepted |
| [0019](0019-a-glide-on-a-context-moves-every-64-samples.md) | A glide on a context moves every 64 samples | Accepted |
| [0020](0020-a-refused-allocation-is-an-error.md) | A refused allocation is an error, not the end | Accepted |
| [0021](0021-constructors-take-an-allocator.md) | Constructors take an Allocator | Accepted |

0003–0006 predate the Cyrius port (Rust v1.0.0) and were re-homed here from
`docs/architecture/` on 2026-08-26; they are domain decisions and survive the port.
