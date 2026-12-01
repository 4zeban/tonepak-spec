# Read and discuss Tonepak

Tonepak describes reusable recipes, exact-base adaptations, and a curator's
package-local tone choices. It belongs to no particular host or plugin vendor.

| If you want to… | Read… |
| --- | --- |
| See how creators, curators, and hosts work together | [Tonepak Field Guide](field-guide.md) |
| Understand the musical collaboration model | [Discussion draft](tonepak-v0-overview.md) |
| Review agreed semantics and the full intended scope | [Tonepak v0 technical draft](../spec/tonepak-v0.md) |
| Implement the current provisional encoding | [Directory profile and wire tables](../spec/directory-profile.md), [split layout](../spec/manifest-layout.md), and [schemas](../schemas/) |
| Edit a real exchange example | [Hand-editing guide](../spec/hand-editing.md) |
| Inspect processing and authored state | [Inline gain](../spec/gain-type.md) and [preset-backed gain/files](../spec/authored-files.md) |
| Match a local external IR | [Cabinet IR declarations and selected inventory receipts](../spec/external-cabinet-ir.md) |
| Check an installed VST3 class/version | [Plugin outline requirements and trusted metadata](../spec/vst3-dependencies.md) |
| Play a VST3 carried inside a Tonepak | [Bundled dependencies](../spec/bundled-vst3.md) |
| Author a distinct immutable live starting state | [Realtime type and pinned offline-base adaptation](../spec/vst3-initial-live-state.md) |
| Author selectable states for a song | [Realtime VST3 song state](../spec/vst3-song-state.md) |
| Author a live chain of VST3 effects, gain and cabinet IRs | [Live effect chains](../spec/live-chains.md) |
| Use an exact local NAM capture | [Native NAM model stage](../spec/nam-model.md) |
| Restore a captured VST3 starting sound | [Bounded component-state profiles](../spec/vst3-component-state.md) |
| Edit one native parameter after state restoration | [Single-parameter adaptation and ordering](../spec/vst3-parameter-overrides.md) |
| Adapt a zero-latency stage | [Zero-latency parameter adaptation](../spec/vst3-zero-latency.md) |
| Attach or retrieve a recipe preview without plugins | [Optional curator-owned WAV and worked authoring](../spec/recipe-previews.md) |
| Distinguish authored metadata from curator advice | [Subject, scope, input guidance, and separate terms](../spec/catalog-metadata.md) |
| Recommend automatic recipe substitutions | [Ordered fallbacks and complete compatibility evidence](../spec/ordered-fallbacks.md) |
| Distinguish discovery, requirements, and actual readiness | [Authored gear and compatibility outcomes](../spec/compatibility.md) |
| Compare plug-in requirements before downloading a pak | [Compatibility summary and matcher](../spec/plugin-compatibility.md) |
| Offer and select manual recipe choices | [Preferred recipes, alternatives, and host listing](../spec/manual-alternatives.md) |
| Complete a pinned outline | [Outline completion without changing the sketch](../spec/outline-completion.md) |
| Add, remove, and move stages | [Sequential edits and final dependency selection](../spec/stage-edits.md) |
| Replace an amp while retaining the base | [Full stage replacement and selected requirements](../spec/stage-replacement.md) |
| Copy an unfamiliar effect and check player types | [Generic extensions and vocal slapback exchange](../spec/extension-types.md) |
| Make an archive editable | [Unpack validated indexed bytes into a new folder](../spec/zip-layout.md#unpack-to-a-new-editable-folder) |
| Package a valid folder for exchange | [Focused pack command and indexed-file policy](../spec/zip-layout.md#package-a-valid-folder) |
| Open a ZIP .tonepak through the same host API | [Bounded archive intake and folder equivalence](../spec/zip-layout.md) |
| Use separate manifests and recipe files | [Implemented split layout](../spec/manifest-layout.md) and [original proposal](../spec/proposals/manifest-and-recipe-files.md) |

For useful feedback, describe a concrete recipe, stage, resource, or edit. Show
two plausible interpretations and what a player, author, curator, or catalog
would observe. Distinguish a flaw in the intended model from an encoding choice
or a feature deliberately absent from the current profile.

The current [authored-file slice](../spec/authored-files.md) implements local
keys, exact byte fingerprints, and storage-independent mapping for gain presets.
The [cabinet IR slice](../spec/external-cabinet-ir.md) adds a bounded exact local
external-file check. Foreign types and full stage replacement now have bounded
implementations. Further encoding work includes broader resources, external
requirements, and routing beyond ordered linear chains. The existing gain examples
test exact ancestry and curation, not a replacement for that broader design. See
[contribution navigation](../CONTRIBUTING.md) for the relevant files and checks.
