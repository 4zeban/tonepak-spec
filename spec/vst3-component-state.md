# VST3 component-state initialization slice

**Status:** implemented bounded complete-recipe state restoration, 2026-11-12.
This adds `org.tonepak.vst3-component-state`, version `0.1-draft.1`, without
changing an issued gain or cabinet type. Ordinary readers remain Python-only;
actual execution is a separate explicit device-free operation using a trusted
optional host. This is not general plugin support, preset import, live playback,
controller-state support, or overrides within this issued state-only type.
A distinct [initial live-state type](vst3-initial-live-state.md) authors realtime
intent explicitly; an offline state stage is never reinterpreted by a live host.
A separate [single-parameter type](vst3-parameter-overrides.md) adds explicitly
ordered post-state processing changes without altering this type.
The [stereo component-state profile](bundled-vst3.md#stereo-component-state-profile),
`0.3-draft.1`, supports inactive auxiliary and event buses with exact
declared latency and tail.

## Authored state and profile

A directly authored complete recipe can declare a VST3 dependency using the
[existing exact class/version rules](vst3-dependencies.md). Its `files` declares
a recipe-local component-state key, raw-byte SHA-256, and exact `bytes` count
from 1 through 65536. The pak's storage-only `resources` maps that exact recipe
and key to a `.bin` file. The same safe bounded intake applies in both directory
layouts. Mappings stay outside logical hashes; byte identity and count stay
inside recipe content. Moving a state file does not change recipe identity.

The stage has the existing ID/name/roles and explicit bypass fields. Its
implementation is exactly:

```json
{
  "type": "org.tonepak.vst3-component-state",
  "version": "0.1-draft.1",
  "settings": {
    "dependencyKey": "processor",
    "componentStateKey": "component",
    "processing": {
      "mode": "offline",
      "sampleRate": 48000,
      "blockFrames": 128,
      "sampleFormat": "float32",
      "inputChannels": 2,
      "outputChannels": 2,
      "latencySamples": 7,
      "tailSamples": 0,
      "warmupFrames": 4096
    }
  }
}
```

All fields are required. Version `0.1-draft.1` defines the fixed seven-sample-latency stereo profile.
The separately versioned [zero-latency profile](vst3-zero-latency.md), `0.2-draft.1`,
requires zero latency and explicit zero event-bus counts; it does not alter
this original profile. For `0.1-draft.1`,
other rates, layouts, latency/tail policies, and warmup procedures need a
separately specified type/profile. No resampling, channel conversion, state
conversion, clipping, gain fitting, or latency compensation is implicit.

The state payload is an **opaque VST3 component stream**, captured by the plugin's
supported `IComponent::getState` operation. A vendor-specific preset file is not necessarily a component stream.
Renaming such a preset does not make it restorable as component state.
Restore the verified bytes through `IComponent::setState` after offline setup
and before first activation/processing. Controller construction/connection is
host bookkeeping; no controller state or authored parameter overrides are
supported by this type. The distinct [native parameter edit](vst3-parameter-overrides.md)
can derive the new parameter-capable implementation while preserving this base
edition and its state-only meaning.

Start from a fresh instance, deactivate the event input, use one stereo audio
input/output bus pair, activate processing, process 4096 silent warmup frames
and discard their output, then process the authored stream. Verify the declared
post-activation latency and tail. No hardware device or editor is involved.
The renderer must report an unsupported/refused procedure, never substitute
default state. Initialization bytes and supported processing choices are fully
authored under this bounded profile; this is not full v0 resource/content closure.

## Validation and execution are separate

Validating the package checks structure, logical hashes, file length and hash,
binding ownership, and reconstruction. The opaque state is not decoded as a
preset and no plug-in runs. Resolving a dependency against inventory is not
evidence that its state can be restored. An execution report may identify the
exact recipe and verified component-state bytes, and must not silently
substitute a default state or claim successful restoration without observing it.

The optional [reference render harness](https://github.com/4zeban/tonepak-reference/blob/main/docs/offline-harness.md)
demonstrates the profile independently of any particular audio engine.
