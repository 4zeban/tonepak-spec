# Tonepak directory profile draft 1

| Item | Value |
| --- | --- |
| Status | Provisional encoding, 2026-11-12 |
| Format value | `tonepak-directory-draft-1` |
| Structural schema | [tonepak-directory-draft-1.schema.json](../schemas/tonepak-directory-draft-1.schema.json) |
| Design reference | [Tonepak v0 semantics](tonepak-v0.md) |
| Practical companion | [Hand-editing guide](hand-editing.md) |

## Contents

1. [Conformance and scope](#1-conformance-and-scope)
2. [Package layout and encoding](#2-package-layout-and-encoding)
3. [Manifest and shared fields](#3-manifest-and-shared-fields)
4. [Recipes and stages](#4-recipes-and-stages)
5. [Exact references and reconstruction](#5-exact-references-and-reconstruction)
6. [Tone entries](#6-tone-entries)
7. [Exact logical fingerprints](#7-exact-logical-fingerprints)
8. [Validation and errors](#8-validation-and-errors)
9. [Deferred work and proposals](#9-deferred-work-and-proposals)

## 1. Conformance and scope

This document specifies the **current experimental wire profile**, rather than
all Tonepak v0 features. Here **MUST** means required for profile validity,
**MUST NOT** means prohibited, and **MAY** identifies an optional field or action.
A valid profile document MUST satisfy both the schema and the semantic rules
below. Profile validity does not establish full v0 conformance, availability in
a host, faithful audio, or publishing rights.

Unknown properties remain prohibited in defined common objects and known
standard implementations. The [foreign extension envelope](extension-types.md)
preserves unfamiliar settings and file bytes without decoding them. Reserved
`org.tonepak` types still require an exact supported structural schema; playback
type availability is a separate selected-player check. Writers MUST NOT label other encodings with this
format value. The schema, examples, and reference validator implement this
profile only. No playback capability is mandatory for the larger v0 design.

## 2. Package layout and encoding

```text
example.tonepak/
└── tonepak.json
```

In the single-file layout, a directory MUST contain a UTF-8 JSON document named
exactly `tonepak.json`. The second [split layout](manifest-layout.md) uses
`manifest.yaml` and separate recipe JSON files, projected into the same logical
document. A directory containing both entry points MUST fail as ambiguous.
The `.tonepak` directory suffix is a convention, not a validation requirement.
The manifest MUST be a regular file, not a symlink, and no larger than 1 MiB.
It MUST NOT contain a byte-order mark, comments, trailing commas, duplicate
object keys, unsupported number tokens, or surrogate code points. Section 7
specifies the restricted JSON value domain and canonical representation.

Both layouts read the manifest and explicitly indexed files as content. The
optional [authored-file slice](authored-files.md) maps recipe-local preset keys
to stored files through `resources`. The [bounded ZIP representation](zip-layout.md)
accepts either layout with the same logical profile.

## 3. Manifest and shared fields

All objects reject properties not listed by the schema. Every field in the
following manifest table is required, including arrays that can be empty. An
optional `resources` array accounts for authored files; its mapping shape and
storage-only role are specified in [authored files](authored-files.md). An optional
`redistribution` declaration concerns collection curation only; see
[metadata ownership](catalog-metadata.md). Optional pak-owned `previews`
attach verified WAV recordings to exact included recipe editions; see the
[preview field table and worked authoring](recipe-previews.md).
Optional [`bundledVst3`](bundled-vst3.md) variants carry native bundles and
license notices for declared plugin class/version requirements.
Optional [`bundledNam`](nam-model.md#bundle-the-capture) entries carry exact NAM
model files and their license notices for included recipes. Optional
[`bundledIr`](external-cabinet-ir.md#bundle-an-exact-cabinet-ir) entries carry exact
cabinet WAVs and their license notices.
For authoring and sharing, see [creator-local paths](privacy.md).

| Field | Wire value | Meaning and constraints |
| --- | --- | --- |
| `format` | string | Exactly `tonepak-directory-draft-1`. |
| `id` | URN string | Continuing pak identity, independent of filename. |
| `revision` | revision string | Human-readable immutable edition label. |
| `fingerprint` | fingerprint string | Exact logical pak content, §7. |
| `name` | display string | Collection name. |
| `curators` | contributor array | 0–32 contributors; separate from recipe toners. |
| `recipes` | recipe array | 1–256 exact included recipe editions, §4. |
| `tones` | tone array | 0–256 offered choices, §6. |

Shared primitive constraints are:

| Value | Constraint |
| --- | --- |
| URN string | 1–256 characters, matching `^urn:[a-z0-9][a-z0-9:._-]*$`. |
| Local ID | 1–80 characters, matching `^[a-z][a-z0-9-]*$`. |
| Revision string | Any nonempty string of at most 80 characters; opaque, not numerically ordered. |
| Display string | Any nonempty string of at most 256 characters. |
| Fingerprint string | `sha256:` followed by exactly 64 lower-case hexadecimal digits. |
| Contributor | Object with required display-string `name` and optional URN-string `id`. |

IDs are compared exactly. Authors assign them; no central registry is required.
`urn:example:...` identifiers are fictional examples. An empty contributor array
means unknown authorship, which is valid. All string limits count Unicode
scalars after JSON decoding, not UTF-8 bytes.

Published pak and recipe editions MUST remain immutable. Changing continuing
content requires a new revision label; a separately curated pak or a newly
authored adaptation gets a new ID. The validator can check one document's
integrity and identity conflicts; it cannot know publication history.

## 4. Recipes and stages

Each recipe MUST contain these common fields:

| Field | Wire value | Meaning |
| --- | --- | --- |
| `kind` | `recipe` or `adaptation` | Chooses the additional required fields below. |
| `id` | URN string | Recipe identity, portable between paks. |
| `revision` | revision string | Edition of this recipe. |
| `fingerprint` | fingerprint string | Exact logical recipe content, §7. |
| `name` | display string | Authored recipe name. |
| `toners` | contributor array | 0–32 authors of this recipe edition. |
| `completeness` | `outline` or `complete` | Authorship status, not a host playback verdict. |

Optional recipe fields `subject`, `intendedScope`, `inputGuidance`, `designedFor`, and
`redistribution` use the bounded [metadata contract](catalog-metadata.md). They
belong to the exact recipe edition, including outlines and adaptations, and
remain separate from tone recommendations and pak/asset terms.

Complete recipes and adaptations may carry [optional authoring sources](authoring-sources.md).
These are editable attachments, not playback dependencies.

Allowed shapes are exclusive:

| `kind` | `completeness` | Additional fields | Meaning |
| --- | --- | --- | --- |
| `recipe` | `outline` | `stages`: 1–256 outline stages | Choices so far, without playback instructions. |
| `recipe` | `complete` | `stages`: 1–256 supported complete stages | Ordered, reproducible starting chain. |
| `adaptation` | `complete` | `base`: exact reference; `edits`: 1–1024 edits | Authored difference against one included outline or complete base. |

An adaptation with `completeness: outline` is not representable by this profile.
A complete adaptation MAY [complete an exact outline base](outline-completion.md).
An adaptation MUST
NOT carry a copied `stages` array. Complete chains have no external resolver, plugin defaults, routing branches,
or implicit settings. The [external cabinet IR slice](external-cabinet-ir.md)
adds exact external declarations and a separately defined candidate stage.
The [component-state slice](vst3-component-state.md) adds a bounded complete
VST3 initialization stage with exact authored binary bytes and explicit profile.
The [preset-backed gain type](authored-files.md) restores
a verified bundled JSON preset. A complete direct recipe or adaptation MAY have
`files`, an array of 1–16 local key/byte-fingerprint declarations. Adaptation-owned
files and dependencies are consumed by its [added](stage-edits.md) and [replacement payloads](stage-replacement.md);
inherited stages keep their existing owners. Outlines cannot own files.

Every stage has required local `id` and display-string `name`. Optional `roles`
is an array of 0–16 unique nonempty strings, each at most 80 characters. Roles
are descriptive and extensible; they MUST NOT determine playback. Stage IDs
MUST be unique in a resulting chain. A renamed or edited stage retains its ID.
Plug-in stages may declare [authored gear requirements](compatibility.md#authored-gear).

An outline stage MAY additionally name `dependencyKeys` for the bounded
[VST3 outline-requirement slice](vst3-dependencies.md); it still has no playback
implementation. A complete stage additionally requires
`bypass` and `implementation`. The following table describes inline gain; the
[new preset-backed type](authored-files.md#3-preset-backed-gain-type) has its own
explicit settings and does not change these inline-gain rules:

| Field | Wire value | Meaning |
| --- | --- | --- |
| `bypass` | boolean | Explicit authored bypass state. |
| `implementation` | object | Exactly `type`, `version`, and `settings`. |
| `implementation.type` | string | Exactly `org.tonepak.gain`. |
| `implementation.version` | string | Exactly `0.1-draft.1`. |
| `implementation.settings` | object | Exactly one `gainMilliDb` integer, from -120000 through 24000. |

The [gain type candidate](gain-type.md) specifies channel preservation,
processing, headroom, and the absence of smoothing or normalization. An inline-gain
stage MUST supply all these fields, even at unity gain or when bypassed.

## 5. Exact references and reconstruction

A recipe reference has exactly three required fields:

| Field | Required match |
| --- | --- |
| `id` | Included recipe's exact URN. |
| `revision` | Included recipe's exact revision string. |
| `fingerprint` | Included recipe's exact logical fingerprint. |

Each `(id, revision)` pair MUST appear at most once in `recipes`. Every base and
tone reference MUST resolve within that same manifest and match all three
fields. An external pointer cannot fulfill inclusion. Several adaptations MAY
share one included base. Included bases need not have tone entries.

The gain `set-parameter` edit has exactly these required fields:

| Field | Allowed value |
| --- | --- |
| `op` | `set-parameter` |
| `stageId` | Existing stage ID in the inherited resulting chain. |
| `parameter` | `gainMilliDb` |
| `value` | Integer from -120000 through 24000. |

To reconstruct, resolve the exact direct base, recursively reconstruct its
chain, and apply edits in array order. A repeated edit to the same parameter
uses the last authored value. Bases MAY be outline or complete, but every stage
in the final complete result MUST have a complete implementation. Missing bases,
cycles, absent targets, and unsupported target types MUST fail. The gain edit
sets the gain parameter while preserving stage ID, position, name, roles, and
bypass. It also applies to a preset-backed gain stage after verified preset
restoration and any explicit override; the inherited file remains scoped to
its declaring exact base recipe. Cabinet IR stages retain their own exact
dependency provenance; current gain parameter edits do not target that type.
The distinct [native parameter edit](vst3-parameter-overrides.md) targets supported
VST3 component-state stages with an exact native ID and explicit domain. The
[general `replace-stage` edit](stage-replacement.md) supplies a full new complete
stage, preserving its target ID and position and binding new local declarations
to the adaptation. [Add/remove/move edits](stage-edits.md) operate sequentially
with explicit ID anchors and first/last positioning. Final complete chains
MUST contain 1–256 stages; intermediate chains MAY be empty but MUST NOT exceed
256 stages. Ancestry MUST terminate within 64 recipe editions per path.

Base revisions MUST remain included with their original contents and credits.
An adaptation's `toners` names its own authors, not replacements for its base's
authors. Readers can recover full credit by walking exact ancestry. Array order
of recipes does not affect reference resolution, although it is fingerprinted.

## 6. Tone entries

| Field | Required | Wire value and meaning |
| --- | --- | --- |
| `id` | Yes | Local ID, unique within this pak. |
| `name` | Yes | Display string shown as the curator's choice. |
| `preferred` | Yes | Exact included recipe reference, §5. |
| `alternatives` | No | Ordered array of 0–16 distinct manual exact included references. |
| `fallbacks` | No | Ordered array of 0–16 distinct exact included references recommended for automatic substitution when known compatible. |
| `aliases` | No | 0–32 unique nonempty discovery strings of at most 80 characters. |
| `recommendation` | No | Nonempty curator guidance of at most 2000 characters. |

A tone MAY offer an outline; that does not make the outline playable. Recipes
are reusable independently of whether a tone offers them. Renaming a tone or
changing its preferred recipe preserves its local ID in a new pak revision.
Chart cues, cue times, and saved bindings belong to charts and hosts. Aliases
are suggestions, not bindings. [Manual alternatives](manual-alternatives.md)
are explicitly selected for that tone and MUST NOT trigger automatic
substitution. [Ordered fallbacks](ordered-fallbacks.md) use a separate opt-in
selection mode combining complete authorship, type support, and external inventory
evidence. A tone MUST NOT repeat an edition across preferred/manual/fallback
offers. Existing explicit checks retain their requested choice.

Optional pak-owned `previews` provide verified WAV bytes for exact included
recipe revisions. Their [wire/reader/authoring contract](recipe-previews.md)
keeps preview availability separate from recipe playback requirements.

## 7. Exact logical fingerprints

All fingerprints here are **calculated**, not placeholder checksums. The prefix
is `sha256:` followed by 64 lower-case hexadecimal digits. For an object:

1. For a pak, project storage to the logical document first, excluding the
   optional top-level `resources` mappings and only `path` from each optional
   pak-owned [recipe preview](recipe-previews.md). Then remove only the object's own
   top-level `fingerprint` field. Keep all logical fields, including recipe
   `files` declarations, nested reference fingerprints, recipe fingerprints,
   and complete `bundledVst3`, `bundledNam` and `bundledIr` declarations.
2. Encode that logical object using the canonical JSON rules below.
3. Hash those UTF-8 bytes with SHA-256; do not add a newline or byte-order mark.

For a recipe, the input is the complete recipe object. For a pak, it is the
entire logical document, after projecting split storage as specified in the
[split layout](manifest-layout.md). Thus the pak includes its exact recipes, curation, and
credits; an adaptation includes its exact base reference and authored edits.
An ID/revision with two fingerprints is a conflict, not a newer edition.
The validator can detect conflicts within one input. Detecting conflicts across
collections requires the reader's external history, which this tool has none of.

Canonical JSON in **this restricted profile** is defined as follows:

- Object keys sort lexicographically by Unicode scalar value. Arrays retain
  their order, including recipes and credits. Whitespace is absent except
  inside strings. Object/array separators are `,` and `:`.
- Strings use JSON double quotes. Escape `"` and `\` with a backslash; use
  `\b`, `\f`, `\n`, `\r`, `\t` for those five controls, and lower-case
  `\u00xx` for remaining U+0000–U+001F characters. Emit all other Unicode
  scalars directly as UTF-8, including `/`; apply no Unicode normalization.
- Only integer number tokens are accepted, with absolute value no greater than
  9007199254740991. Emit base-10 without a plus sign or leading zeroes; zero
  emits `0`. Booleans are `true` and `false`. This schema has no null values.
- Reject duplicate object keys, fractional/exponent number tokens, non-finite
  values, and surrogate code points. These restrictions avoid pretending that
  this small Python implementation is a general JSON canonicalization standard.

Moving the collection, changing JSON indentation or key order, or placing the
same manifest in a differently compressed container does not change its
fingerprint. The [bounded ZIP reader](zip-layout.md) applies the same logical
checks to indexed archive members and separately validates archive intake.
The implemented [split layout](manifest-layout.md) also preserves fingerprints
when a recipe file is renamed and its index updated. The bounded
[authored-file slice](authored-files.md) specifies exact byte identities and
excludes physical mappings, so moving a preset also preserves logical identity.
Future resource kinds still require explicit logical inputs; this slice does
not define arbitrary assets or external dependencies.

## 8. Validation and errors

`tools/validate.py DIRECTORY` first decodes the selected bounded layout, projects
split YAML/JSON storage into the logical document, validates its structure
against the bundled schema, verifies every recipe and pak fingerprint, then
resolves exact references and reconstructs adaptations. It rejects duplicate
ID/revision pairs, duplicate tone or stage IDs, absent/conflicting bases and tone
references, nonterminating ancestry, unsupported edit targets, and incomplete
resulting chains. JSON Schema alone cannot enforce these cross-object rules.
The validator does not rewrite manifests or silently update references.

The manifest must be a regular file, not a symlink, within the given directory,
and at most 1 MiB. Split layout adds an 8 MiB total indexed-input bound and
safe recipe-file intake as specified in its [layout rules](manifest-layout.md).
Authored presets in either layout share the same per-file and aggregate bounds.
Indexed [preview WAVs](recipe-previews.md) may use up to 4 MiB each and
indexed [VST3 bundle files](bundled-vst3.md) may use up to 8 MiB each. The
8 MiB total bound applies to every indexed file together. Previews and
bundled builds belong to the pak and do not affect recipe fingerprints.
Schema limits include 256 recipes, 256 tones, 256 stages per
base, and 1024 edits per adaptation. Ancestry is limited to 64 recipes per path.
The decoder limits nesting to 32 levels. These are this tool/profile's resource
bounds, not a promise that arbitrary package readers are safe. Ordinary
validation opens indexed files as data. The portable intake path assumes a stable
directory during reading; POSIX no-follow intake is used where available.

`--fingerprints` is an authoring diagnostic: it validates syntax and structure
and prints calculated fingerprints without checking stored hashes or ancestry.
Resource intake checks mappings and file availability, but this diagnostic does
not verify authored byte fingerprints or preset settings.
Update referenced fingerprints in dependency order before expecting validation
to pass. It does not certify a package.


The validator reports these human-readable diagnostic categories. They are not
stable machine-readable error codes. It normally stops at its first failure;
a hash error can therefore conceal a later reference or edit error.

| Diagnostic or condition | Check layer | What to inspect |
| --- | --- | --- |
| Decode, unsupported token, duplicate key, nesting, size, symlink, file access | Input | UTF-8, restricted JSON/YAML syntax, and package bounds. |
| `schema at ...` | JSON Schema | Missing/extra fields, unsupported shapes/types, values and limits. |
| `recipe fingerprint mismatch` | Semantic integrity | Changed recipe content without a new calculated fingerprint. |
| `pak fingerprint mismatch` | Semantic integrity | Changed curation, recipes, or references without recalculating the pak. |
| `duplicate recipe ID/revision`, `duplicate stage ID`, `duplicate tone ID` | Semantic identity | Ambiguous identities in one manifest or chain. |
| `missing exact recipe`, `conflicting recipe fingerprint`, `duplicate recipe choice in tone` | Semantic references | Included edition and reference triple disagree. |
| Missing/duplicate resource mapping, undeclared key, nonexact mapping recipe | Resource accounting | Every owning recipe/key needs one exact local mapping. |
| `authored file fingerprint mismatch`, preset `schema at ...` | Authored data | Exact stored bytes and valid reproducible preset settings. |
| `ancestry cycle`, `ancestry exceeds 64 recipes` | Semantic reconstruction | Cyclic or excessive inheritance. |
| `edit target missing`, unsupported gain target, replacement ID conflict, incomplete chain | Semantic reconstruction | Final completeness and edit targets. |

On successful ordinary validation, the command exits 0 and prints reconstructed
chains and ancestry credits. Invalid input exits 1 and prints `INVALID` to
standard error. `--fingerprints` exits 0 after structural validation only; its
success MUST NOT be treated as a semantic validation result. Command-line usage
errors are handled separately by the argument parser.

## 9. Deferred work and proposals

This profile intentionally cannot encode general plugin playback/state beyond
[bounded component-state initialization](vst3-component-state.md) and
[VST3 dependency metadata](vst3-dependencies.md), general IR processing, vendor-preset import,
general resource kinds or external requirements beyond the
[bounded cabinet IR slice](external-cabinet-ir.md) and
[bundled VST3 targets](bundled-vst3.md),
unfamiliar standard types beyond the [foreign extension slice](extension-types.md),
automatic selection policies beyond the [bounded ordered fallback protocol](ordered-fallbacks.md), routing edits beyond the ordered linear-chain operations, mixed direct outlines,
outline-valued adaptations, or redistribution declarations beyond the bounded
[recipe/pak/authored-file metadata slice](catalog-metadata.md). These
remain in the design; they are not replaced by gain-only semantics. Archive features beyond the [bounded ZIP reader](zip-layout.md), host inventory
and compatibility, playback, catalog protocols,
revision-history conflict detection, and prototype migration are also deferred.
No playback capability is mandatory for the larger v0 design.

The [split manifest layout](manifest-layout.md) implements the second accepted
directory encoding. Its [original proposal](proposals/manifest-and-recipe-files.md)
retains the rationale. Both encodings preserve this profile's logical document
and fingerprint rules; no broader v0 capability is implied.
