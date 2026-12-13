# VST3 class dependency slice

**Status:** implemented device-free metadata matching, 2026-11-12. This slice
declares a chosen VST3 audio class and accepted exact version strings. It does
not load a plugin binary, initialize a component, prepare DSP, restore a preset,
set parameters, access audio hardware, or establish playback support.

## Recipe declaration

This metadata-only slice uses **outline recipes**. A separately specified
[complete component-state slice](vst3-component-state.md) reuses the same
identity/version declarations. An outline stage
MAY have `dependencyKeys`, a nonempty array of at most 16 unique local keys.
Every key must name a declaration in that recipe's optional `dependencies`
array; every declaration must be used by a stage. Keys are unique per recipe.
The recipe stays an outline: identifying a plugin does not author its starting
sound or convert it to a complete recipe. A host inventory can satisfy a declared
requirement while the recipe remains unplayable as authored.

Each plugin declaration has the following fields:

| Field | Meaning |
| --- | --- |
| `key` | Required recipe-local ID. |
| `kind` | Required `plugin`. |
| `format` | Required `vst3`. |
| `name` | Required display name; never identity. |
| `classId` | Required 16-byte audio-class ID encoded as 32 upper-case hexadecimal characters. |
| `authoredVersion` | Required exact nonempty class version string, at most 80 characters. |
| `acceptedVersions` | Optional array of at most 32 unique explicitly compatible version strings. |

The accepted set is the authored string plus the explicitly accepted strings.
No ranges, numeric coercion, trimming, semantic-version ordering, inferred newer
compatibility, module-wide version, product name, or bundle/plist fallback is
used. Version and identity must belong to **the same audio class**. A controller,
compatibility class, or another audio class cannot supply the missing version.
Declarations are logical recipe content; host installation paths are not.

The [example](https://github.com/4zeban/tonepak-reference/blob/main/examples/vst3-dependencies.tonepak/tonepak.json) has three
outline choices for a synthetic audio class
`0123456789ABCDEF0011223344556677`: exact `2.1.0`, authored `2.0.0` with no
substitute, and authored `2.0.0` explicitly accepting `2.1.0`.

## Trusted host inputs

Ordinary validation, `--fingerprints`, and `--canonical` read no plugin metadata.
For selected dependency resolution, pass explicit trusted host input:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#vst3-dependencies).

`--vst3-moduleinfo` reads a caller-selected installed `moduleinfo.json`. It
examines only entries whose `Category` is exactly `Audio Module Class`, binding
that entry's `CID` to its own `Version`. Hexadecimal CIDs are normalized to
upper case; version strings remain exact. Standard generated trailing commas
are supported without altering quoted strings. Comments, duplicate keys,
ambiguous duplicate audio CIDs, malformed identities, and excessive data produce
unknown metadata, never a guessed match. A valid different CID can prove an
identity mismatch even if that different class has no version.

This is **publisher-supplied class metadata**, read fresh from the explicitly
trusted installed file. It is not independent factory/binary verification.
Receipts identify `metadataKind`, each class's `source`, and the raw metadata
file SHA-256. Missing or unusable version data for the selected class is unknown;
the reader never opens an executable or probes `Info.plist` to fill gaps.

A host that performs its own verification can instead supply a JSON file via
`--plugin-inventory`, matching the [inventory schema](../schemas/tonepak-vst3-inventory-draft-1.schema.json):

```json
{
  "format": "tonepak-vst3-inventory-draft-1",
  "entries": [{
    "classId": "0123456789ABCDEF0011223344556677",
    "version": "2.1.0",
    "verified": true,
    "source": "factory-class-info"
  }]
}
```

`source` is `factory-class-info` or `vst3-moduleinfo`; `verified: true` is a
**trusted host assertion**, not cryptographic proof produced by this tool.
False means the entry cannot establish availability. The reader validates the
input schema but cannot attest the truth, freshness, or binary binding of a
host's assertions. Supply such files from a trusted host, never from a pak.
An inventory may declare `classIdContext`, an object with `platform`
(`macos`, `windows`, or `linux`) and `encoding` (`factory-bytes` or
`canonical-guid`). All entries in that inventory use that context.
For portable parameter references, canonical GUID text is the recipe's normal
identity. A Windows factory-byte inventory uses the Windows field order.
A [selectable-block song-state dependency](vst3-song-state.md#exact-identity-across-platforms)
may also declare `windowsRawClassId`; this opts that dependency into explicit
platform identities without changing the state or exact-version requirement.
If an eligible dependency declares `windowsRawClassId`, use **only** that Windows identity,
converting its representation if necessary. With no context and an explicit
Windows override, the result is unknown: neither candidate ID may be guessed.
With no context and no override, compare the strings as supplied (portable
references expect canonical GUID text; other references expect their authored
factory ID). A raw `moduleinfo` input does not establish platform context or
an executable digest; use a trusted inventory for those facts.

An inventory entry can supply `moduleSha256`, the lower-case SHA-256 of the
actual executable bytes for that same installed class. When a stage pins this
digest, missing evidence is unknown and a different digest is unmet. An
authored-version-only stage cannot use a different class version even if the
dependency lists it. Class, version and executable hash cannot be assembled
from different candidates.

An empty verified inventory is valid evidence of an empty searched inventory.
Duplicate class IDs within one metadata input are ambiguous and rejected;
different installed versions can be supplied as separate inputs.

Inputs are regular files supplied by the caller, at most 16 files, 1 MiB each,
4 MiB total, depth 32, and 256 class entries per input. No directory discovery,
downloads, helper execution, or package-provided metadata path runs. Resolution
loads metadata only if the selected recipe actually declares plugin requirements.
IR candidate matching continues independently through the same selected flow.

## Receipts and verification

The common host-facing entry point is
`tools.external_ir.resolve_dependencies(document, reconstructed, selected, moduleinfo=..., plugin_inventories=...)`.
The older `resolve_external_ir` entry point remains an alias. Receipt scope is
`external-dependency-inventory`; plugin outlines also report
`recipeCompleteness: outline`. The receipt reports what it did not assess: gear availability, processing
configuration, native trust, and actual preparation. This status is not
recipe completion or playback. Different stage policies sharing a dependency
key are assessed separately.

| Status/reason | Meaning | Exit |
| --- | --- | --- |
| `met` / `exact-plugin-version` | Same audio class and authored version. | 0 |
| `met` / `explicitly-compatible-plugin-version` | Same class and explicitly accepted version. | 0 |
| `unmet` / `incompatible-plugin-version` | Same verified class, version outside the declared set. | 1 |
| `unmet` / `plugin-identity-mismatch` | Supplied verified audio identities differ. | 1 |
| `unmet` / `missing-from-supplied-plugin-inventory` | No matching class in the explicitly supplied empty/absent inventory. | 1 |
| `unmet` / `authored-version-required` | This stage requires the authored version, even if the dependency contains alternatives. | 1 |
| `unmet` / `module-fingerprint-mismatch` | The same installed candidate has a different executable digest. | 1 |
| `unknown` / `module-fingerprint-unknown` | The otherwise matching candidate lacks executable digest evidence. | 3 |
| `unknown` / `class-id-context-unknown` | A portable Windows override cannot be interpreted without platform and ID representation. | 3 |
| `unknown` / `no-plugin-inventory-supplied` | No authorized plugin inventory searched. | 3 |
| `unknown` / `unverified-plugin-metadata` | Relevant metadata is incomplete, unverified, malformed, unreadable, or bounded out. | 3 |

An exact authored match takes summary precedence over a compatible match.
Any trusted satisfying instance can meet the requirement; otherwise uncertainty
prevents claiming a proven miss. Unmet refers only to the supplied inventory.
Invalid package and CLI behavior remain as previously specified.
The reference tests exercise exact and accepted versions, identity mismatch,
missing or ambiguous class metadata, trailing commas, and selected-recipe
isolation with generated metadata. They do not execute a plug-in.
