# Foreign extension types: preserve first, assess the selected player separately

**Status:** implemented common representation and type-availability check,
2026-11-12. This first unfamiliar-type slice allows independent publisher
instructions and authored files to travel intact without a type-specific reader.
It implements no slapback DSP, audio operation, or plugin loading.

## Common implementation envelope

A complete stage can carry a foreign implementation with exactly these fields:

| Field | Meaning |
| --- | --- |
| `type` | Lower-case namespaced identifier, at most 256 characters. |
| `version` | Exact nonempty string, at most 80 characters. |
| `settings` | Opaque object preserved as logical recipe content. |
| `fileKeys` | Required array of 0–16 unique recipe-local authored-file keys. |
| `dependencyKeys` | Required array of 0–16 unique recipe-local external-dependency keys. |

The identifier grammar is `^[a-z][a-z0-9]*(?:[.-][a-z0-9]+)+$`. This bounded
foreign branch excludes `org.tonepak` and its descendants. Existing standard
types keep their exact schemas; malformed settings, unknown versions, or extra
fields cannot evade them through the generic branch. Unknown future standard
types remain outside this particular foreign-type slice.

No extension identifier is allowlisted by the reader. It knows the common
envelope, common file/dependency declarations, bounds, and fingerprints. Every
referenced local key must be declared, and every declaration must be accounted
for by a stage. Existing dependency kinds remain the current IR/VST3 subset.
Publisher-specific file formats or dependency kinds are not silently inferred.

Settings use this profile's existing bounded canonical JSON value domain:
objects, arrays, strings, booleans, and safe integers. Floating-point/null
settings remain unsupported by this encoding. Authored files are arbitrary
bounded **bytes**, including non-JSON content; their fingerprints and optional
declared length are checked without interpreting their format. Known standard
consumers still perform their existing decodes. Sharing a key with an extension
does not bypass validation required by a known consumer of those same bytes.

A curator can copy the recipe object, exact bases, common declarations, and
all keyed bytes, then update the new pak's physical mappings. The recipe ID,
revision, credits, type/version, opaque settings and logical fingerprint stay
unchanged. Recipe-local keys remain scoped to their declaring recipe even when
stages are inherited. Derived `fileSources` and `dependencySources` in inspection
output identify the exact declaring recipe and local key; they are not authored
stage fields. Storage paths are not recipe content. Changes to authored
file bytes require new declared identity and recipe revision; silent byte changes
are rejected. Passing common validation does not certify a foreign decoder's
settings/preset semantics or prove that any player implements that type.

## Example publisher definition: vocal slapback version 1

`org.example.vocal-slapback`, exact version `1`, is a fictional independent
publisher's demonstration type. Its public playback definition is:

- `settings.presetKey` names a key listed in common `fileKeys`. Optional nested
  `presentation` data is descriptive and has no sound effect.
- The authored JSON file has `format: example-vocal-slapback-preset-1`,
  `sampleRateHz: 48000`, `delayFrames: 4320`, `dryGainMilliDb: 0`,
  `echoGainMilliDb: -12000`, `feedbackMillionths: 0`, and
  `channelMode: independent`.
- At 48 kHz, each channel independently produces
  `y[n] = x[n] + 10^(-12000/20000) * x[n-4320]`. History starts at zero.
  This is one 90 ms echo at -12 dB, with unity dry signal, no feedback, clipping,
  normalization, channel mixing, or implicit resampling. Bypass passes input.
- Other processing conditions or playback-affecting changes require another
  version. Tone-transition timing remains the host's choice.

This definition makes the fixture understandable; the common validator never
uses it or decodes that preset. The original 209-byte preset and its nested
settings appear in [the original pak](https://github.com/4zeban/tonepak-reference/blob/main/examples/vocal-slapback.tonepak/README.md).
[A separately curated split pak](https://github.com/4zeban/tonepak-reference/blob/main/examples/vocal-slapback-recurated.tonepak/README.md)
copies the same recipe and bytes while moving the preset to another path.
Both preserve:

```text
Recipe: sha256:e979a280adcbf57d3a5ebfc4a1477ffee83c9b99ca578ea1c4e0c864ab85ff45
Preset: sha256:5090456e33584f7a0e58b0022c3bce0505c18a46f1ba77a1f59d1a03db999f46
```

Their pak IDs and curation differ, so their pak fingerprints differ. Moving
only a mapped preset inside one pak preserves that pak's logical fingerprint
as well. Both examples include an independent ordinary inline-gain recipe.

## Player type availability: a separate gate

`--check-types` compares **one selected effective chain** with the requesting
player's explicitly stated exact type/version inventory. It prints machine JSON
to stdout and human-readable missing-type diagnostics to stderr. It processes
no audio and loads no implementation. For a player that declares inline gain
but does not implement the example extension:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#extension-types).

The vocal check exits 1 and reports:

```text
UNSUPPORTED TYPE: org.example.vocal-slapback @ 1 (stages: vocal-echo)
```

Its JSON scope is `player-type-availability`, status `unmet`, reason
`unsupported-required-type`, with exact type/version and affected stage IDs.
The independent dry recipe reports `met` and exits 0. An inventory supporting
version `2` does not establish support for required version `1`. No supplied
inventory yields `unknown`/exit 3; an outline is also unknown. Up to 64 explicit
`--supported-type TYPE VERSION` pairs are accepted. A matching declaration is a
player assertion, not a probe or a guarantee of successful DSP.

Existing `--resolve` retains **external-dependency-inventory-only** scope. It
can report `met` for this extension recipe because there are no external
requirements, while `--check-types` reports its missing implementation. Neither
status alone establishes playability. Authoring completeness, package integrity,
player type support, external resources, processing conditions and actual runtime
remain distinct. An unsupported type does not block the independent dry choice;
corrupt indexed bytes still make the pak fail the existing integrity gate.

The focused check validates both layouts, compares recipe/preset identities,
copies and relocates a preset without rehashing logical content, rejects changed
bytes, preserves arbitrary unfamiliar settings/non-JSON files and inherited
requirements, and protects malformed standard types:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#extension-types).
