# One native parameter after component-state restoration

**Status:** implemented bounded device-free slice, 2026-11-12. The new type is
`org.tonepak.vst3-component-state-parameter`, version `0.1-draft.1`. It restores
the same verified component bytes and processing profile as the
[state-only type](vst3-component-state.md), then supplies exactly one native
VST3 parameter point. The issued state-only type still accepts no overrides.

## Wire instruction and ordering

The new type has the state-only type's exact settings plus required `parameter`:

```json
{"nativeId":42,"domain":"normalized-millionths","value":1000000}
```

`nativeId` is the exact unsigned 32-bit VST3 ParamID, not an enumeration index,
title, guessed name, or vendor preset field. `value` is an integer from 0 through
1000000; the VST3 normalized value is `value / 1000000`. This retains the profile's
integer-only canonicalization. No other domain or implicit conversion is allowed.

An adaptation can add or change that one parameter using:

```json
{
  "op": "set-vst3-parameter",
  "stageId": "processor",
  "nativeId": 42,
  "domain": "normalized-millionths",
  "value": 1000000
}
```

The target must be a supported component-state stage. Reconstruction preserves
its stable stage ID, bypass flag, exact state/dependency provenance, and profile.
An edit may reaffirm or replace the
[authored gear declaration](compatibility.md#authored-gear) for the resulting
stage; omission clears that declaration. For a state-only target, the adaptation's resulting implementation becomes the
new parameter type above. The base recipe object and its issued type are not
rewritten. A later edit can change the same parameter's value; a second distinct
native ID on that stage is refused by this single-parameter profile.

Execution order is fixed: verify state bytes → fresh instance and exact native
class/version → offline setup → component `setState` → enumerate post-state
parameter metadata by native ID → validate writable/automatable status and value
→ activate → supply one `IParamValueQueue` point at sample offset 0 of the first
warmup process block → process the remaining warmup and signal without replaying
the point. No controller-only setter substitutes for processing delivery.

Unknown/ambiguous IDs, read-only or nonautomatable parameters, out-of-range
values, and values between discrete steps fail closed. There is no clamping,
ignored point, default-state fallback, parameter-name lookup, or state restore
after the override. The [zero-latency profile](vst3-zero-latency.md) adds an explicit
`0.2-draft.1` zero-latency/no-event profile for this edit; the original `0.1-draft.1` profile is unchanged. Native receipt fields identify the authored
ID/domain/value,
observed flags/steps, ordering, and actual `getPoint` reads. The bridge checks
those observations before publishing output. Inventory `--resolve` still checks
plugin identity/version only; it does not certify parameter support. That check
occurs in explicit native execution after restoration.

The optional helper uses distinct trusted protocol
`tonepak-vst3-offline-state-parameter-1`. Protocol `tonepak-vst3-offline-state-1`
rejects a parameter payload. Both use the same bounded private snapshots,
device-free lifecycle, input profile, output staging, and exclusive publication.
