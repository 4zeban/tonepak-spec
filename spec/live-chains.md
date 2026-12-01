# Live effect chains

A complete recipe can describe an ordered live chain using the shared stage
types below. Each stage processes Float32 at 48 kHz in its declared layout. Run active stages
in recipe order and pass samples through bypassed stages. A host advertises
the type versions it can prepare and refuses a chain it cannot reproduce.
The recipe carries no device binding, output authorization, or cue timing.

## Channel layouts

The [NAM model stage](nam-model.md) is mono. VST3 parameter stages and the
`0.2-draft.1` gain and cabinet types are stereo. Gain and cabinet IR
`0.3-draft.1` retain their processing rules and require `settings.layout`
with `mono` or `stereo`. They preserve the declared layout.

`org.tonepak.channel-map @ 0.1-draft.1` has one setting, `mode`.
`mono-to-stereo` copies the mono signal to both channels. `stereo-to-mono`
computes `0.5 * left + 0.5 * right`. Supply a map wherever adjacent
stages have different layouts. The chain accepts the first stage's input
layout and returns the last stage's output layout. A layout-changing map
must be active. Any device routing outside the authored chain belongs to
the host.

## VST3 parameters

`org.tonepak.vst3-live-parameters @ 0.1-draft.1` starts a fresh instance in its
factory-default state. `dependencyKey` names a plugin dependency in the
declaring recipe. The installed audio class and version must satisfy that
dependency, and the installed executable must match `moduleSha256` exactly.
The optional `bundleName` is a basename hint. The host supplies trusted local
candidates and verifies their identity before loading a plugin.

Apply `parameters` in array order after selecting the configuration. Each
entry has a unique unsigned 32-bit VST3 `id` and a `normalizedValue` in [0, 1].
The host must identify a writable control for each ID. An empty array uses
factory defaults. There can be up to 128 assignments.

```json
{
  "parameters": [{"id": 12, "normalizedValue": "0.375"}],
  "processing": {"blockFrames": [64, 128, 256, 512]}
}
```

The optional `processing` settings follow the [selectable VST3 block size
rules](vst3-song-state.md#selectable-plugin-block-size). Each plugin in a chain
can declare its own setup maximum and preference. The host chooses an
available configuration and verifies local preparation. A setup maximum
does not set the device buffer. This initial chain profile uses stages with
zero reported processing latency for the selected configuration.

## Gain and cabinet IR

`org.tonepak.gain @ 0.2-draft.1` multiplies both channels by `linearGain` in
[0, 16]. Other settings and dependencies are absent.

`org.tonepak.cabinet-ir @ 0.2-draft.1` names an exact [external cabinet IR
dependency](external-cabinet-ir.md) using `dependencyKey`. The dependency is
a mono 48 kHz WAVE. `channelMode` is `mono-per-channel`. Compute the sum of
squares of the decoded taps. When it is at least 10⁻⁸, scale the taps to
`normalizationL2Target` in (0, 1]. Below that threshold use the original taps.
For each channel, convolve using that kernel starting with zero history, then
apply `outputGain` in [0, 64]. No resampling or channel mixing occurs.

Parameter values and amplitudes are finite base-10 strings read at binary64
precision. The strings preserve the authored values in recipe fingerprints.
Host paths and discovery hints do not authorize asset loading.

### Portable VST3 parameter references

`org.tonepak.vst3-live-parameters @ 0.2-draft.1` uses the same factory-default
stereo parameter stage, but MUST NOT declare `moduleSha256`. Its recipe-local
plugin dependency MUST match the **exact authored version** and MUST NOT name
accepted alternatives. The dependency's `classId` is the canonical VST3 GUID
spelling: 32 uppercase hex digits without separators. For Windows COM-ordered
factory bytes, reverse the first 4-byte, 2-byte, and 2-byte fields independently;
the remaining eight bytes are unchanged. macOS factory bytes are already in
canonical order. Some plug-ins publish a Windows factory ID that does not
follow that mapping. An author who has verified both builds MAY set
`windowsRawClassId` on the portable dependency, with the exact Windows factory
bytes in uppercase hexadecimal. On Windows that explicit ID MUST be used
instead of the derived one; do not try both. The optional `bundleName` is still
a hint, not an identity.
A portable dependency key cannot also be used by a nonportable VST3 stage.

Before applying the stage, the host MUST verify the selected local class and
version, the required stereo Float32 processing layout, and each requested
writable parameter ID. The host maps IDs to the selected build's controls;
parameter enumeration order need not agree across platforms. A compatible
host also binds the selected executable's exact identity between probe and
load. No part of this mode depends on the display name. The author's decision
to use a portable reference does not guarantee identical DSP across builds.

A portable recipe can be reference-only or use separately indexed
[bundled VST3 builds](bundled-vst3.md). The latter are still verified byte for
byte and subject to the host's native-code trust policy. Version 0.1 continues
to require the authored binary hash. Captured plug-in state is not made
portable by this extension.
