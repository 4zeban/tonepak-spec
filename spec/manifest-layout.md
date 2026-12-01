# Split manifest layout draft 1

**Status:** implemented provisional directory encoding, 2026-11-12. This second
storage layout carries the same logical profile as
[directory draft 1](directory-profile.md). The layout itself adds no playback types or logical
fields; optional [authored gain presets](authored-files.md) work in both layouts. The [original proposal](proposals/manifest-and-recipe-files.md) records
its rationale; the requirements here govern the implemented layout.

## Contents

1. [Layout and detection](#1-layout-and-detection)
2. [Manifest and recipe schemas](#2-manifest-and-recipe-schemas)
3. [YAML subset](#3-yaml-subset)
4. [Indexed file intake](#4-indexed-file-intake)
5. [Logical projection and fingerprints](#5-logical-projection-and-fingerprints)
6. [Validation and limits](#6-validation-and-limits)

## 1. Layout and detection

```text
night-signal-split.tonepak/
├── manifest.yaml
└── recipes/
    ├── album-level.json
    └── chorus-level.json
```

An input directory MUST contain exactly one recognized entry point:
`tonepak.json` for the single-file layout or `manifest.yaml` for this layout.
Presence of both MUST fail as ambiguous, even if one is invalid or a symlink.
A split manifest MUST declare `layout: tonepak-manifest-draft-1`. Unknown
identifiers MUST fail; readers MUST NOT guess another interpretation.

The manifest is the index. Only its listed files participate. Names do not
identify recipes, discover requirements, or establish a base relationship.
An unlisted file is not an implicit resource. The [bounded ZIP reader](zip-layout.md)
accepts the same layout, while also inspecting unindexed member metadata for
archive safety.

## 2. Manifest and recipe schemas

| Field | Required | Meaning |
| --- | --- | --- |
| `layout` | Yes | Exactly `tonepak-manifest-draft-1`; storage discriminator. |
| `id`, `revision`, `fingerprint`, `name` | Yes | Same pak identity and metadata as directory draft 1. |
| `curators` | Yes | Same contributor array, including valid empty array. |
| `recipes` | Yes | Ordered array of 1–256 unique recipe paths, §4. |
| `tones` | Yes | Same package-local tone array and exact recipe references. |
| `resources` | No | Collection-local authored-file mappings, excluded from logical fingerprints. |
| `previews` | No | Pak-owned [recipe preview WAV declarations](recipe-previews.md). |
| `bundledVst3` | No | [Exact native bundles and license notice declarations](bundled-vst3.md), included in logical fingerprints. |
| `bundledIr` | No | [Exact cabinet IR WAV and license notice declarations](external-cabinet-ir.md#bundle-an-exact-cabinet-ir), included in logical fingerprints. |
| `bundledNam` | No | [Exact NAM model file and license notice declarations](nam-model.md#bundle-the-capture), included in logical fingerprints. |
| `redistribution` | No | Collection-curation declaration, separate from recipe and asset terms; [metadata contract](catalog-metadata.md). |

There is no `format` field in the YAML index. All unlisted properties are
prohibited. The [manifest schema](../schemas/tonepak-manifest-draft-1.schema.json)
reuses common declarations from the logical profile. Each recipe JSON file
MUST contain exactly one recipe object matching the
[recipe schema](../schemas/tonepak-recipe-draft-1.schema.json), not a wrapper,
external reference, recipe array, or patch to a path. Recipes follow the
existing bounded JSON, canonicalization, completeness, and edit rules.

The bundled schemas have URN `$id` values under `urn:tonepak:schema:`. Independent
validators MUST register the bundled schemas locally by those IDs to resolve
their references. The reference validator uses a local registry with no network
retrieval. The `$ref` words in schemas are schema machinery; package contents
cannot supply schemas or cause external retrieval.

## 3. YAML subset

The index MUST be one UTF-8 YAML document with unique string mapping keys and
no byte-order mark. Block and flow mappings/sequences, comments, quoted strings,
and ordinary scalar strings are supported. The resulting data model MUST
contain only strings, booleans, integers, arrays, and objects, with the existing
scalar and nesting bounds. Explicit field types still come from the schema.

The reader uses PyYAML 6.x scalar classification but constructs only this subset:

| Scalar form | Treatment |
| --- | --- |
| Quoted strings, including `"1"`, `"true"`, and `"2026-11-12"` | Strings. |
| Plain strings classified as strings | Strings. |
| Plain `true` or `false`, lower case | Booleans. |
| Plain integers matching `-?(0\|[1-9][0-9]*)` | Decimal integers within the existing safe range. |
| Floats, nulls, timestamps, non-JSON numeric spellings, other boolean spellings | Rejected; quote the value if it is a string label. |

YAML anchors, aliases, merges, explicit tags (including standard tags), and
directives MUST be rejected. Duplicate keys MUST be rejected rather than
silently overwritten. Numeric-looking revisions need quotes; the reader MUST
NOT coerce typed scalars into strings to make a schema check pass. These rules
are a restricted YAML profile, not a claim to support every YAML feature.

## 4. Indexed file intake

Recipe paths MUST be relative POSIX spellings of at most 240 characters:
zero or more directory segments, followed by a `.json` filename. Each segment
uses only lower-case ASCII letters, digits, `_`, and `-`; the final `.json`
suffix is literal. The exact grammar is:

```text
(?:[a-z0-9_-]+/)*[a-z0-9_-]+\.json
```

No leading slash, empty segment, `.`, `..`, backslash, drive letter, colon,
percent encoding, upper-case alias, or trailing whitespace is accepted.
The bundled VST3 extension defines its own portable, case-preserving bundle
paths under `plugins/`.
Paths MUST be unique. Every indexed file MUST exist, be regular, and stay
within the selected root. Symlinks, junctions, other reparse points, and
symlinked parent directories MUST be rejected. Multiple paths to the same
physical file are rejected as aliases. Missing files cannot be acquired from a
link or inferred from a recipe's name.

The reference tool resolves the user-selected root first. On supported POSIX
systems it opens indexed paths relative to directory descriptors with
no-follow flags. Its portable path checks each component for symlinks/reparse
points and checks the resolved path and opened regular file. **The portable
path assumes the directory is stable while reading:** it does not protect
against another process swapping path components between checks and opening.
Use an isolated, unchanged copy for validation. This is a reference-tool
concurrency limit, not a requirement that the format use POSIX or Windows.

## 5. Logical projection and fingerprints

The projection into the draft-1 logical document is
exactly:

1. Remove storage-only `layout` and optional `resources` mappings.
2. Insert `format: tonepak-directory-draft-1`.
3. Replace the ordered recipe path array with the ordered recipe objects.
4. Preserve every other field, including stored fingerprints and references.

Apply the existing logical validation and fingerprint function to that document.
Recipe file paths, YAML comments/formatting, and JSON indentation are not logical
content. Renaming a side file and updating its pointer preserves all logical
fingerprints. Recipe order remains logical array order and is fingerprinted.
Changing authored bytes changes the recipe's logical content after parsing;
mere recipe JSON reformatting does not. The [authored-preset extension](authored-files.md)
binds exact file bytes through declarations in the recipe; those declarations
remain in logical content while physical mappings do not.

Both [Night Signal layouts](https://github.com/4zeban/tonepak-reference/blob/main/examples/night-signal-split.tonepak/README.md)
therefore share the exact same pak fingerprint:

```text
sha256:92cf53d8cfc3876c4c504f19f1feb4dcfe83a4d4f45e4c980c75c9cecf2cd871
```

`--canonical` first performs full validation, then emits the entire projected
logical document as canonical UTF-8 JSON, including its fingerprint, with no
final newline. This supports byte-for-byte comparisons through the CLI.
`--fingerprints` remains a calculation aid rather than semantic verification.

## 6. Validation and limits

Both layouts converge on the same schema and semantic checks: recipe and pak
fingerprints, identity uniqueness, exact bases and tone references, terminating
ancestry, completeness, and edit reconstruction. The index and side files also
get their own structural checks before projection. A YAML/entry-point/path/file
error fails intake before logical validation. Ordinary validation exits 0 on
success or 1 with `INVALID` on rejection.

| Bound | Value |
| --- | --- |
| Each manifest, recipe file, or authored preset | 1 MiB |
| Total distinct indexed input, including optional bundle and notice files | 8 MiB |
| Indexed recipe count | 1–256 |
| YAML parser events | At most 100000 |
| JSON/YAML value nesting | At most 32 levels |
| Recipe path | At most 240 characters |
| Remaining logical limits | Unchanged from directory profile draft 1 |

The validator uses Python 3.10+, `jsonschema` 4.x, and PyYAML 6.x. Its portable
intake path is exercised locally; native Windows behavior has not been verified
by this change. No hardware, network lookups, package code, or plugin binaries are accessed.
ZIP member data is read only by the separately bounded [container intake](zip-layout.md).
See the [authored-file slice](authored-files.md) for recipe data and the
[bundled VST3 extension](bundled-vst3.md) for pak-owned native builds.
