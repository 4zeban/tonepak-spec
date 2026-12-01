# Zero-latency VST3 state and parameter profile

Version `0.2-draft.1` of both `org.tonepak.vst3-component-state` and
`org.tonepak.vst3-component-state-parameter` specifies this offline profile:

| Processing field | Required value |
| --- | --- |
| `mode`, `sampleFormat` | `offline`, `float32` |
| `sampleRate`, `blockFrames` | 48000, 128 |
| `inputChannels`, `outputChannels` | 2, 2 |
| `latencySamples`, `tailSamples` | 0, 0 |
| `eventInputBuses`, `eventOutputBuses` | 0, 0, both explicitly declared |
| `warmupFrames` | 4096 silent frames, output discarded |

The seven-sample-latency `0.1-draft.1` profile remains unchanged and does
not accept this processing declaration. The optional helper independently
checks the declared topology, latency, and tail. The trusted helper protocols
are `tonepak-vst3-offline-state-zero-1` and
`tonepak-vst3-offline-state-parameter-zero-1`, respectively.

## Capture and adaptation

The optional host can capture an initialized component after offline setup,
without processing, creating an editor, or opening audio hardware. Call
`tonepak-vst3-state --capture-zero CAPTURE_PLAN` with a caller-owned plan,
not a file extracted from a package. The JSON plan selects
`tonepak-vst3-capture-zero-1`, an authorized absolute `bundle` path and new
absolute `outputState` path, and the exact `classId` and class `version`.
Capture bounds the component stream to 65536 bytes, records native parameter
metadata, and publishes the raw stream only after cleanup. The captured
state does not imply a reset to a factory preset.

Declare the resulting exact bytes in a complete recipe. An adaptation can
pin that recipe and write a verified native parameter after restoration.
For example, if the processor reports parameter ID 42 as a writable continuous
control and the stage is named `equalizer`:

```json
{"op":"set-vst3-parameter","stageId":"equalizer","nativeId":42,"domain":"normalized-millionths","value":750000}
```

This supplies one point at normalized value 0.75. It neither edits the base
nor promises a particular dB change. Multiple native reads of the same point
are not multiple authored edits. See [parameter overrides](vst3-parameter-overrides.md)
for admission and ordering.

## Check the signal change

An implementation can render base, adaptation, and base again in fresh
instances using the same controlled stimulus and declared profile. Compare
the surrounding base renders to detect accidental changes to the base.
For a frequency-selective edit, measure the target and distant bands
separately instead of inferring their changes from a parameter label.
Numerical checks cover only the exact inputs and processing profile exercised.
The optional [reference harness](https://github.com/4zeban/tonepak-reference/blob/main/docs/offline-harness.md)
includes a measurement example.
