# VST3 song state

`org.tonepak.vst3-song-state @ 0.1-draft.1` describes a restored stereo
VST3 instance that a host can select during song playback. It uses the exact
file, dependency, settings and real-time processing requirements of the
[initial live-state type](vst3-initial-live-state.md). The two types have
different playback contracts and players advertise support for each separately.

For every selected sound, prepare a distinct instance and restore its verified
component stream before activation. Select between those instances at the host's
chart cues. Selection never changes the component state of the instance
processing the active audio block. A host can mix the backing independently.
Instrument routing, transport, transitions and output authorization belong to
the host. No playback permissions are conveyed by a recipe.

The first desktop player accepts one active song-state stage per complete
recipe, exact authored plugin class and version, stereo Float32 at 48 kHz in
128-frame blocks, matching declared latency up to 128 frames across the bank,
and zero declared tail. It refuses missing dependencies, unsupported processing
conditions and offline-only or fixed-session recipes. A toner may pin an
existing offline recipe as the base of a new adaptation and explicitly author
the song-state stage, mapping the exact captured bytes into that adaptation.

## Selectable plugin block size

`org.tonepak.vst3-song-state @ 0.2-draft.1` retains this state and playback
contract and allows several VST3 `maxSamplesPerBlock` configurations. Omit
`processing.blockFrames` to let the host choose. An author may supply a single
maximum, an array of up to 16 distinct maxima, or an inclusive
`{"minimum": 64, "maximum": 512}` range. An optional
`processing.preferredBlockFrames` must satisfy that declaration. For example,
`"blockFrames": [64, 128, 256], "preferredBlockFrames": 128` makes all three
maxima available and expresses a preference for 128.

The selected maximum applies to plugin setup. Individual calls can contain
fewer frames. The host chooses and manages the audio device buffer. It can
split larger render blocks into several calls. The same authored state must
restore with stereo Float32 at 48 kHz and the declared latency and tail at
each advertised configuration. Hosts check their selected configuration on
the local plugin. Capture and reference test settings can be recorded with
the authoring evidence. They do not determine the hardware buffer.

In `0.2-draft.1`, `tailSamples` is `0` for a declared zero tail or
`4294967295` for VST3's unbounded-tail declaration (`kInfiniteTail`). The
sentinel expresses the absence of a finite maximum. A host that admits it
uses an explicit end for finite capture and an explicit transition or stop
for live playback. The channel fields describe the active main buses. A host
may deactivate an auxiliary input and supply silence for it. The recipe uses
the main input as its audio source.

Existing `0.1-draft.1` recipes continue to use the 128-frame plugin maximum.
A player advertises support by exact type and version.

## Exact identity across platforms

A `0.2-draft.1` song-state dependency may declare `windowsRawClassId` when
the same authored component state restores on a corresponding Windows class.
On Windows use only that explicit ID, interpreted as factory bytes. On other
platforms continue to use `classId`. If the field is omitted, the existing
authored factory-ID interpretation remains unchanged. Never guess from a plug-in
name, try both IDs, or accept a different version. The host still verifies the
exact authored version and qualifies the same state bytes on the local binary,
including the declared processing contract. This is not a guarantee of matching
audio or access to the same installed gear.

## Use in a live chain

A [live chain](live-chains.md) can include a song-state stage with the same
state, dependency, and processing settings. Prepare its stereo instance
independently and restore the exact component stream before the chain becomes
active. The instance occupies the stage's position in the signal path and
contributes its declared latency. A host checks the combined latency of the
prepared chain against its playback limits.
