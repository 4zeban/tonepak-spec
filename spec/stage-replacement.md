# Replace a stage without changing its identity

**Status:** implemented bounded adaptation edit, 2026-11-12. This operation
replaces one complete stage at its existing position. It supports every current
complete-stage wire shape, including foreign extensions. The later
[add/remove/move operations](stage-edits.md) compose with this edit. A complete adaptation MAY also [fill a pinned outline](outline-completion.md).
Outline-valued adaptations and audio execution remain outside these operations.

## Wire contract

An adaptation's ordered `edits` array MAY contain:

```json
{
  "op": "replace-stage",
  "stageId": "amp",
  "stage": {
    "id": "amp",
    "name": "Fictional Amp B",
    "roles": ["amp"],
    "bypass": false,
    "implementation": {
      "type": "org.example.amp-b",
      "version": "1",
      "settings": {"presetKey": "amp-preset"},
      "fileKeys": ["amp-preset"],
      "dependencyKeys": ["amp-plugin"]
    }
  }
}
```

| Field | Requirement |
| --- | --- |
| `op` | Exactly `replace-stage`. |
| `stageId` | Existing ID in the chain produced by the base and preceding edits. |
| `stage` | Full complete-stage object using the existing stage schema. |
| `stage.id` | MUST equal `stageId`; checked semantically outside JSON Schema. |

No other edit fields are permitted. Reconstruction MUST replace the entire
stage object in its existing array slot, retaining only that slot and its ID.
It MUST NOT merge settings or inherit the old name, roles, bypass, type,
version, files, or dependency bindings. Omitted optional roles become absent.
Unchanged stages retain all their settings and exact declaring-recipe bindings.
A later parameter edit targets the new stage and must satisfy that type's
existing parameter-edit rules. Several replacements of the same slot are
applied in authored order; the last replacement supplies that slot's stage.

A complete adaptation MAY carry `files` and `dependencies` using the same
shapes and bounds as a directly authored complete recipe. These declarations
belong to the adaptation, and MUST account exactly for local keys consumed by
its **added and replacement payloads**, including payloads superseded or removed
by later edits.
Inherited stages do not consume the adaptation's keys. A replacement MUST
explicitly declare its own required keys in the adaptation; a matching key name
in a base does not fulfill them. Sharing identical stored bytes is allowed
through separately pinned mappings. The common resource intake and known
preset/state decoding rules apply before reconstruction.

Derived file/dependency sources for the new stage MUST name the adaptation's
exact ID, revision, and fingerprint. Sources of unchanged stages MUST retain
their prior exact owner. Only dependencies reached from the selected effective
chain are requirements for `--resolve`. Removing one consumer does not remove
a dependency still used by an unchanged stage. The exact included base and its
credits, file mappings, byte verification, and fingerprint remain mandatory,
even when the selected adaptation no longer consumes its amp resources.

Both layouts use the same operation, schemas, reconstruction, and hashes. The
replacement payload and the adaptation's declarations participate in its
logical fingerprint. Collection-local `resources` paths remain storage-only.

## Focused exchange and checks

[The worked pak](https://github.com/4zeban/tonepak-reference/blob/main/examples/amp-replacement.tonepak/tonepak.json) includes
Jules's exact Amp A base and Mira's Amp B replacement. Both chains have
`input-gain`, `amp`, `output-gain` in that order. The gains stay at -3 dB and
-6 dB. Each recipe owns a different small original preset under `amp-preset`
and an independent plugin declaration under `amp-plugin`. The removed amp's
`warmthMillionths` setting is absent from the replacement.

The foreign amp types and the A/B VST3 class IDs are **fictional fixtures**.
The presets are illustrative original data, not vendor presets or native VST3
component states. The [synthetic inventories](https://github.com/4zeban/tonepak-reference/blob/main/examples/amp-replacement-inventories/README.md)
exercise requirement selection; their assertions do not describe installed
plugins. No amp DSP or playback support is claimed.

From the repository root with the documented Python dependencies:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#stage-replacement).

The replacement resolves `met` with only class `BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB`
version `1.0.0`; the base returns `unmet` because it needs class
`AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA`. The old-only inventory produces the reverse.
`--resolve` retains its external-inventory scope. Separately, `--check-types`
with inline gain and `org.example.amp-b @ 1` supports the selected adaptation
and reports the base's `org.example.amp-a @ 1` as unsupported. Neither check
establishes playback.

The focused checks compare base reconstruction alone, in the exchange, and
after adaptation reconstruction; they assert identical base objects, credits,
fingerprint, and pre/post stages. They also retain a shared base-owned
dependency through an unchanged stage, exercise a standard preset-backed gain
replacement followed by a parameter edit, and reject missing targets,
conflicting IDs, missing own declarations, malformed reserved standard stages,
and changed preset bytes.

| Logical object | Exact fingerprint |
| --- | --- |
| Included Amp A base | `sha256:4661f07a4bb9a6a89abf933e1d707ad9812368b59ea5c8711839524d2b75474b` |
| Amp B adaptation | `sha256:a78cfe9f69657d44f053d03873be36a9927245f7327d46ff80179f7ffcab41b4` |
| Exchange pak | `sha256:1e0145128e185942dd8c68550c685890285a6fbeea0bdcca2519e68d6798e972` |
