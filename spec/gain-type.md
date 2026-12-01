# Gain type candidate, version 0.1-draft.1

Identifier: `org.tonepak.gain`, version: `0.1-draft.1`.
This is a proposed standard operation in an experimental profile, not an
adopted mandatory playback type. A playback-affecting change needs a new type
version. The namespace is a proposal, not evidence of domain ownership.

A stage supplies `bypass` explicitly and has exactly one setting,
`gainMilliDb`, an integer from -120000 to 24000 inclusive. One thousand units
mean one decibel. For every input sample in every channel:

```text
output = input                               if bypass is true
output = input * 10^(gainMilliDb / 20000)     otherwise
```

Channel count, order, and sample rate are preserved. The operation adds no
clipping, normalization, filtering, latency, smoothing, or cross-channel mixing.
All settings establish the starting sound; there is no saved session state or
external resource. A player must have enough numeric headroom to preserve the
operation or report that it cannot satisfy it. The type does not promise
bit-for-bit equality between arithmetic implementations.

The implementation object is:

```json
{
  "type": "org.tonepak.gain",
  "version": "0.1-draft.1",
  "settings": {"gainMilliDb": -6000}
}
```

Its surrounding stage carries the stable `id`, optional descriptive `roles`,
`name`, and explicit `bypass`. Roles do not change playback. The profile's sole
edit operation sets the `gainMilliDb` parameter of an identified inherited gain
stage. This operation changes that stage's authored setting and preserves its
ID, order, bypass, name, and roles. This slice has no performance controls,
tone-transition behavior, routing branches, or device-level input trim.
