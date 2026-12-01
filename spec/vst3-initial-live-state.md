# Explicit single initial VST3 state for live processing

**Status:** experimental bounded encoding and reference-host bridge,
2026-11-13. `org.tonepak.vst3-initial-live-state @ 0.1-draft.1` is distinct from
all issued offline state types. It authors a fresh immutable initial state for
realtime processing. Merely changing a host command cannot reinterpret an
offline recipe as live. Structural validity, plugin inventory, device-free
realtime qualification, native live preparation and actual audible output are
separate observations.

## Required settings

The stage retains its stable ID/name/bypass shape. Settings contain exactly
`dependencyKey`, `componentStateKey`, and this required `processing` object:

```json
{
  "mode": "realtime",
  "sampleRate": 48000,
  "blockFrames": 128,
  "sampleFormat": "float32",
  "inputChannels": 2,
  "outputChannels": 2,
  "latencySamples": 7,
  "tailSamples": 0
}
```

Version `0.1-draft.1` permits integer latency from 0 through 128, authored
explicitly and verified against the restored plugin after realtime setup and
activation. The remaining values are fixed as shown. No `warmupFrames`, offline
mode, parameter overrides, controller-state record or unspecified fallback is
accepted. There is no prescribed offline warmup or silent rendering procedure.
Live device/session startup remains the host's responsibility.

The recipe-local file declaration binds the supported VST3 component stream's
exact raw bytes and SHA-256, 1–65536 bytes. The exact owning recipe/key is mapped
through ordinary pak-local `resources`. The dependency is an ordinary VST3
plugin declaration with exact class ID and authored version. File relocation
and shared stored state use the existing resource rules. A vendor preset file
is not automatically a component stream.

## Required interpretation and bounded backend

A supporting host verifies bytes, constructs a fresh instance of the exact
class/version, requests stereo Float32/48k/128 **realtime** setup, restores the
component state before first activation, performs supported controller component
synchronization, deactivates any allowed event input, and verifies the unchanged
audio layout, declared latency and zero tail. Refusal must be explicit; default
state, offline setup, arbitrary version substitution, stage bypass and ignored
parameters are not substitutes. Installed licensed/model content can remain a
local prerequisite; the state declaration does not prove content independence.

An optional native backend can use the installed SDK's
`single_initial_live_state_v1` and a distinct fixed-purpose native plan. Its
qualified graph is one explicit host mono→stereo duplication followed by one
nonbypassed state stage. The implementation dispatches on this exact type/version
and matches its declared plugin; it does not inspect song names or assume every
VST3 is supported. Runtime metadata and native preparation must admit the actual
binary/state/profile. Other chains, types, versions and parameter-capable stages
remain unsupported for this live slice. Stereo transport duplication is explicit
host routing, outside the recipe's logical identity.

A tone cannot be replaced or mutated during this session. Existing host input
trim/master controls remain separate from authored plugin parameters. The host
prepares disarmed, validates a current device fingerprint and explicit canonical
channel addresses, and grants at most one finite output authorization under its
existing ceiling/stop/cleanup policy. Permissions, hardware access and output
arming are never granted by a pak. Device-free metadata or plan checks establish
neither realtime safety nor physical latency nor audibility.

## Pinned offline base, explicit live adaptation

A `replace-stage` adaptation can retain an exact offline base recipe and its
stable stage ID while declaring the live type. The replacement explicitly owns
its dependency and file references. It may declare the same verified component
bytes when appropriate, but changing processing purpose must be explicit, not
inferred by the host. A native parameter edit on this live type is refused.

Normal readers can validate and catalog this artifact without plugins/devices:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#vst3-initial-live-state).

Unknown players report the required type/version instead of treating it as the
old offline state type. Existing offline recipes/fingerprints remain unchanged.
