# Optional authoring sources

A complete recipe or adaptation MAY include editable source material, such as a
native preset for one stage or a project for the whole recipe. This helps the next
creator adapt a tone using an authoring tool of their choice. An authoring source
is never part of the playback chain. The recipe's stages and their declared
playback dependencies remain authoritative for playback.

`authoringSources`, if present, contains 1–16 objects:

| Field | Meaning |
| --- | --- |
| `fileKey` | Recipe-local key in [files](authored-files.md), with an exact `bytes` count and raw-byte fingerprint. |
| `format` | A namespaced, lower-case, dot-separated format identifier, e.g. `org.example.rig-project`. No registry or vendor integration is required. |
| `filename` | Suggested portable basename with extension, e.g. `clean-rig.project`. This is not a storage path. |
| `relationship` | `capture-source`: the authored input used for this scope's captured configuration. `starting-point`: useful editable material that is not claimed to reproduce the authored result. |
| `stageId` | Optional exact local stage ID. If omitted, the source describes the recipe as a whole. |
| `contributors` | Optional 1–32 credits using the standard contributor shape. |

Each source key MUST occur only once in the list and MUST NOT be referenced by a
playback stage. Each file uses the usual exact-recipe resource mapping and the
existing 1–65536 byte bound. Storage names follow the resource grammar, so opaque
content can be stored under a neutral `.bin` path. The file's media format is not
inferred from that path. The descriptor and file declaration contribute to recipe
identity; moving the physical resource without changing its bytes does not.

A stage-scoped source MUST point to a stage authored by this recipe: a directly
authored stage, or an adaptation's added or fully replaced stage. The base's source
remains available under its exact base revision. It is not promoted to a source
for the adapted result, even if the scope has not changed. For example, adding a
post-gain stage does not invalidate the base's source for its unchanged plug-in
stage, but a preset for the original plug-in settings is not the capture source
for a recapture made after changing the reverb. An author can label older material
`starting-point` when including it in a new revision.

A reader performing full package integrity validation verifies the mapping, byte
count, and fingerprint without loading or parsing the authoring format. A playback
consumer treats the attachment as opaque and MUST NOT resolve it as a playback
dependency. Lack of format support is not a playback incompatibility. An
authoring tool can offer explicit export or import, but a filename hint neither
authorizes writing to an existing path nor implies that an external application
should be launched automatically.

Authors MUST have permission to share the source and any content it encloses.
Record terms on the corresponding `files` declaration, not on the playback
stage. Including a file does not grant rights to the authoring tool, its assets,
or its plug-ins. Review attachments for [local paths and private data](privacy.md);
a digest only verifies bytes, not their contents, provenance, or safety.
