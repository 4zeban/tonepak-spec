# Authored gain presets and resource mappings

**Status:** implemented bounded draft slice, 2026-11-12. The current profile
can carry authored JSON gain presets. The later
[component-state slice](vst3-component-state.md) reuses these file/mapping rules
for opaque `.bin` state. The [foreign extension slice](extension-types.md)
also verifies arbitrary authored bytes without a type-specific decoder. This gain slice adds a **new candidate type**,
not a change to `org.tonepak.gain` version `0.1-draft.1`. It does not define general
plugin state, IR, executable resources, or external dependency resolution.
[ZIP container intake](zip-layout.md) is separately bounded.

## Contents

1. [Recipe-local identity](#1-recipe-local-identity)
2. [Collection-local storage](#2-collection-local-storage)
3. [Preset-backed gain type](#3-preset-backed-gain-type)
4. [Verification and inspection](#4-verification-and-inspection)
5. [Copying and relocation](#5-copying-and-relocation)

## 1. Recipe-local identity

A directly authored complete recipe or complete adaptation MAY carry a nonempty `files` array of at
most 16 declarations. Each declaration has exactly:

| Field | Meaning |
| --- | --- |
| `key` | Stable recipe-local ID, using the existing local-ID syntax. |
| `fingerprint` | `sha256:` and 64 lower-case hexadecimal digits, hashing the exact authored file bytes. |
| `bytes` | Optional exact byte count, 1–65536; mandatory for the component-state slice. |
| `redistribution` | Optional declaration owned by this asset; see [metadata and terms](catalog-metadata.md). |

Keys MUST be unique within their recipe. Two recipes MAY use the same key for
different content. The `files` array and its byte fingerprints are logical
recipe content and participate in the recipe fingerprint. The bytes do not
need to be embedded in the recipe JSON.

Every declared key must be used by a supported file-consuming stage or declared
as an [optional authoring source](authoring-sources.md) in its owning recipe.
Those uses are disjoint. Every used key must be declared there. The gain slice
uses preset-backed gain; the component-state slice uses its own typed key.
Several stages MAY use one declared playback file. An adaptation owns keys used
by its [added](stage-edits.md) and [full replacement stage payloads](stage-replacement.md);
inherited stages keep their existing owners and do not consume its declarations.
An adaptation can also inherit a preset-backed stage and edit its gain; that file
remains owned by the exact included base that declares it. Outlines cannot own files.

File fingerprints hash **raw bytes**, without JSON canonicalization or newline
removal. Reformatting an authored preset changes its byte identity, even if it
would restore the same numeric gain. Changing those bytes requires a new file
fingerprint and recipe revision; changing the recipe's declaration changes its
logical fingerprint. Recipe JSON itself continues to use logical canonical
fingerprints, so reformatting the recipe document alone has no such effect.

## 2. Collection-local storage

Both `tonepak.json` and split `manifest.yaml` accept optional `resources`, an
array of at most 256 mappings. Omission is equivalent to an empty mapping set.
Each mapping has exactly:

| Field | Meaning |
| --- | --- |
| `recipe` | Exact included recipe reference: ID, revision, and fingerprint. |
| `key` | One `files` key declared by that exact recipe. |
| `path` | Collection-relative stored `.json` or `.bin` resource path. |

Every declared file in **every included recipe**, including unoffered bases,
MUST have exactly one mapping. Duplicate, undeclared, absent, or incorrectly
pinned mappings fail. A source link or matching filename cannot replace an
included authored file. The triple plus local key makes the binding unambiguous.

Mappings MAY share a stored path if its bytes match each declaration's exact
fingerprint. Identical bytes can therefore be stored once. Two different paths
to the same physical file via hard links remain prohibited by the intake alias
rule; use one explicit shared path instead. Recipe-file path uniqueness is
unchanged.

Paths follow the bounded lower-case ASCII grammar with `.json` or `.bin` suffix, with no
absolute paths, traversal, aliases, symlink/reparse points, or unlisted reads.
The same regular-file checks, 1 MiB per-file bound, and 8 MiB aggregate bound
cover both layouts' manifests, recipe side files, and distinct stored presets.
Shared paths are read once and verified against every owning declaration.
The [portable intake concurrency limitation](manifest-layout.md#4-indexed-file-intake)
still applies.

`resources` is **storage-only**. For the pak's logical projection, remove the
top-level mapping field entirely, then apply the existing fingerprint rules.
Do not remove recipe `files` declarations. The split layout also continues to
remove its `layout` field and replace recipe paths with ordered recipe objects.
`--canonical` emits this logical document without physical mappings. Existing
documents without mappings keep exactly their prior fingerprints.

Moving a preset and updating only `resources[].path` needs no new logical pak
revision or fingerprint. Starting a separately curated collection needs a new
pak ID; it does not change copied recipe identities, credits, or fingerprints.

## 3. Preset-backed gain type

Identifier: `org.tonepak.gain-preset`; version: `0.1-draft.1`. Like the existing
gain candidate, the identifier is a namespace proposal. A playback-affecting
change requires a new type version.

The surrounding stage has the existing stable `id`, `name`, optional `roles`,
and explicit `bypass`. Its implementation has exactly `type`, `version`, and
`settings`:

```json
{
  "type": "org.tonepak.gain-preset",
  "version": "0.1-draft.1",
  "settings": {"presetKey": "input-preset"}
}
```

Settings require `presetKey`. An optional `gainMilliDb` integer is an explicit
override, in the existing -120000 through 24000 range. No other setting is
allowed. The declared file MUST decode under the existing bounded JSON rules
and match the [gain-preset schema](../schemas/tonepak-gain-preset-draft-1.schema.json):

```json
{
  "format": "tonepak-gain-preset-draft-1",
  "gainMilliDb": -6000
}
```

These are its only fields, both required. First verify the exact bytes and
restore the preset's gain; then apply any explicit stage override. In an
adaptation, apply ordered `set-parameter` edits to the inherited resulting
setting after reconstruction. The supported parameter remains `gainMilliDb`.
A missing preset is an error even if an override or bypass is present; the
authored file and base contents must remain recoverable.

For each channel and sample, output equals input when bypassed, otherwise
`input * 10^(gainMilliDb / 20000)`. Channel order/count and sample rate are
preserved. There is no added clipping, normalization, filtering, latency,
smoothing, or mixing. Adequate headroom is required; bit-for-bit arithmetic
matching is not promised. This new type's restoration procedure does not alter
the issued inline-gain type's settings or meaning.

## 4. Verification and inspection

Ordinary directory validation checks mapping ownership, safely reads indexed
bytes, verifies their exact byte fingerprints, validates the preset format and
settings, and reconstructs the effective chain. It verifies included base files
even when only an adaptation is offered. A valid digest alone cannot make
malformed or out-of-range preset settings valid.

CLI inspection prints the effective gain and preset key with its declaring
recipe ID/revision. The Python reconstruction result additionally carries
derived stage `presetSource` metadata, identifying the exact owning recipe and
local key. This provenance survives inheritance. It is inspection output, not
an allowed authored stage field. The original recipe object is not rewritten.

`load_directory()` returns a dictionary-compatible snapshot plus indexed bytes
in its `authored_files` attribute. `validate(snapshot)` rechecks those bytes.
If passing a plain dictionary instead, supply the same bytes explicitly through
`validate(document, authored_files=snapshot.authored_files)`. Pure JSON data
without the authored bytes cannot certify a preset-backed recipe. The snapshot
does not attest subsequent file changes; reload the directory to verify them.

`--fingerprints` remains an authoring aid: intake checks mappings and bounded
file availability, but the diagnostic does not verify byte digests, stored
logical hashes, preset contents, or reconstructability. Run ordinary validation
before treating the pak as valid.

## 5. Copying and relocation

The [original example](https://github.com/4zeban/tonepak-reference/blob/main/examples/preset-gain.tonepak/README.md) is a single-file
pak curated by Sam. The [re-curated example](https://github.com/4zeban/tonepak-reference/blob/main/examples/preset-gain-recurated.tonepak/README.md)
is a split pak curated by Rowan under another pak ID. It copies both exact
recipes and their credits and stores the same preset at a different path.
Jules's base remains included, and Mira's adaptation supplies the offered tone.

Run from the repository root:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#authored-files).

Both examples restore -6000 milli-dB for the base and -3000 for the adaptation.
The two recipe hash lines are identical; the separately curated paks have
different IDs and fingerprints. The focused check also copies the original to
a new pak ID, relocates its preset, compares fully validated canonical CLI
output before/after relocation, and rejects modified bytes or missing mappings.
It covers shared storage, scoped keys, exact mapping references, state-before-
override behavior, and the existing safe file boundary without adding a general
resource resolver.
