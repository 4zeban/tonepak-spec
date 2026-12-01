# Authored metadata and curator guidance

**Status:** implemented provisional metadata fields and a device-free catalog
view, 2026-11-12. These fields support discovery and preserve declarations.
They do not impose playback requirements, classify instruments, evaluate
permissions, or introduce a catalog service, ratings, or popularity data.

## Recipe-owned fields

Each exact recipe edition, including an outline or adaptation, MAY carry:

| Field | Bounded wire shape | Meaning |
| --- | --- | --- |
| `subject` | Nonempty object with optional `artist`, `album`, `song`, `section` strings (1–256 characters each) and `description` (1–2000). No other keys. | Descriptive associations, not intended reuse. A description alone is valid. |
| `intendedScope` | Ordered array of 0–16 unique nonempty strings, each at most 80 characters. | Extensible intended-reuse tags. Suggested tags include `artist`, `album`, `song`, `section`; none is required. |
| `designedFor` | Ordered array of 1–16 distinct objects, each with `publisher`, `family`, and optional `variant` (nonempty strings, at most 128 characters each). No other keys. | Creator-supplied discovery labels for products or families of plug-ins. |
| `inputGuidance` | Nonempty string, at most 2000 characters. | Informational advice for guitar, voice, another source, or an unclassified input. |
| `redistribution` | One declaration object as specified below. | Supplied terms for this exact recipe edition. |

Omission means the author supplied no value. Readers MUST NOT infer scope tags
from subject fields, subject associations from a curator recommendation, or
processing/device constraints from input guidance. A description of a song can
coexist with album scope. A publisher can be an individual, project, or
company. A family can name a single product or a coordinated set. An omitted
variant is unspecified, not a claim that all variants work. For example,
`{"publisher":"Example Audio","family":"Example Amp","variant":"Studio"}`
may help someone find a recipe. It is not an exporter name, a filesystem
path, a plug-in identity, evidence of gear availability, or a load decision.
See [compatibility outcomes](compatibility.md). Required input filtering or gain belongs in the
chain; device trim remains a host choice.

These fields are authored recipe content and participate in its logical
fingerprint. Changing them requires a new recipe edition. Copying the exact
recipe into another pak preserves its metadata, toner credits, and fingerprint.
Adaptations own their own metadata. This slice does not synthesize missing
fields by merging ancestry; a catalog can inspect each exact ancestor separately.

## Redistribution declarations and ownership

The optional `redistribution` field has exactly **one** of these shapes:

```json
{"standardId": "CC-BY-4.0"}
```

```json
{"terms": "The author's supplied redistribution terms."}
```

`standardId` is a single claimed standard identifier: 1–128 ASCII characters
matching `^[A-Za-z0-9][A-Za-z0-9.+-]*$`. The reader checks syntax, not registry
membership or legal applicability. Expressions combining several identifiers
are outside this small shape; supplied text can describe more detailed terms.
`terms` is nonempty text of at most 8000 characters. Both keys together, an
empty object, or additional keys are invalid.

The same optional declaration is available independently on:

| Owner | Declaration applies to | Fingerprint ownership |
| --- | --- | --- |
| Recipe/adaptation | That edition's authored recipe content. | Recipe and containing pak. |
| Recipe `files[]` declaration | That recipe-local authored asset. | Declaring recipe and containing pak; raw file digest remains a digest of bytes only. |
| Pak | The collection's curation. | Pak only. |

These declarations MUST NOT replace or merge one another. A base's terms do
not fill an adaptation's absent declaration; a recipe's terms do not fill an
asset's absent declaration; collection terms do not determine included content
terms. Inherited assets retain their exact declaring recipe and declaration.
Every included base and its credits/terms remain intact. Current asset coverage
is the existing authored-file slice, not new external resource kinds.

An absent declaration is valid and means **redistribution terms unspecified**.
The catalog reports `{"status":"unspecified"}` in that case. A supplied
object is reported unchanged as `{"status":"declared","declaration":...}`.
Neither status is a permission decision, confirmation of ownership, entitlement,
or a combined license. Credit alone grants no permission. These declarations neither select nor inherit the separate repository license.

## Curator-owned guidance and catalog view

A tone's existing `recommendation` remains pak-owned text of at most 2000
characters. It does not revise the offered recipe's subject, scope, or input
guidance. Pak curators and recipe toners remain distinct credits.

After normal directory loading and validation, hosts may call
`catalog_view(document, reconstructed)` from the reference validator, or run:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#catalog-metadata).

The JSON receipt has `scope: catalog-metadata` and separate sections:

| Section | Data and provenance |
| --- | --- |
| `curation` | Exact pak reference/name, curator credits, collection redistribution declaration, and tone offers/recommendations. |
| `recipes[]` | Exact recipe reference/name, kind/completeness, own toner credits, authored metadata, own redistribution declaration, authored-file declarations, and exact ancestry references. Includes unoffered recipes/bases. |

Only supplied subject/scope/input/discovery fields appear in `authoredMetadata`. Missing
terms get the explicit unspecified status for each owner, even when another
owner supplies terms. Ancestry references address entries in the same recipe
list; no effective license or inferred metadata is emitted.

`--list-tones` also includes a tone's recommendation when present, alongside
its exact offers. The pak identity in that receipt identifies the curation
source. Both listing modes validate integrity and load only indexed package
files; neither searches a host inventory, loads a plugin, or executes DSP.
Existing selected dependency/type checks retain their separate meaning.

## Two curations of the same authored recipes

[Sam's single-file pak](https://github.com/4zeban/tonepak-reference/blob/main/examples/catalog-metadata.tonepak/tonepak.json) contains
Jules's *Album Vocal Level*: subject artist *The Example Ensemble*, album
*Night Signals*, intended scope `artist` and `album`, and close-miked vocal
input guidance. Sam recommends it for the chorus on **track three**. That
recommendation does not add a song subject or song scope.

[Rowan's split pak](https://github.com/4zeban/tonepak-reference/blob/main/examples/catalog-metadata-recurated.tonepak/manifest.yaml)
copies the exact recipes and bytes, moves the preset, and recommends the same
recipe for **track seven**. Its curator and collection terms are independent.
Mira's included gain adaptation and its distinct declaration retain Jules's
exact base. An unoffered dry-gain recipe has no metadata or terms declaration;
its catalog status is unspecified, with no inherited policy.

The declarations are explicitly illustrative supplied statements, without a
redistribution grant. The original preset is a small public JSON gain fixture;
no vendor state, licensed IR, or plugin binary is included.

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#catalog-metadata).

The focused checks compare exact recipe metadata/credits/hashes and file bytes
across both layouts, distinguish each declaration owner and absent terms,
exercise general input guidance/extensible tags, reject malformed or oversized
metadata, and distinguish recipe-hash changes from curation-only pak changes.

The shared *Album Vocal Level* fingerprint is
`sha256:03d0f5e5aa142cc6d0bc088a4ecaf8339ffe2070491f82c1e16233e25215932e`;
*Album Vocal Lift* is
`sha256:8710428c5cc7dcd00918e31aaef4fcbb9bab0384c99a3d18d8136a21dafb8da3`.
Older editions without these optional fields keep their existing fingerprints.
