# Native NAM model stage

`org.tonepak.nam-model @ 0.1-draft.1` runs a Neural Amp Modeler capture in
mono at the model's explicitly declared 48 kHz sample rate. `dependencyKey`
names a recipe-local `nam-model` dependency. When the file is a slimmable
container, `childIndex` selects one child by its zero-based position in the
file's `config.submodels` array. A standalone model omits `childIndex`.

The dependency carries `key`, `kind`, `name`, `fingerprint`, `bytes`, and
`sampleRate` (48000). Its fingerprint hashes the complete original `.nam`
file bytes, and `bytes` is the exact length up to 2 MiB. Optional
`filenameHint` helps locate an asset in the host's own trusted inventory.
Matching these fields identifies the file. Supported model shapes, selected
child, sample rate and block capacity are verified by the playback runtime.
The same model and child can be prepared at different session block sizes.

```json
{
  "type": "org.tonepak.nam-model",
  "version": "0.1-draft.1",
  "settings": {"dependencyKey": "capture", "childIndex": 1}
}
```

Prepare a fresh mono instance off the audio callback using the model's
required warm-up. Run the selected model at unity around the stage. Express
authored input and output levels with gain stages. Metadata can describe
capture calibration and gear. Cabinet convolution occurs only when the chain
explicitly includes a cabinet stage. A full-rig capture may already include
the sound of the cabinet and microphone.

## Bundle the capture

Use the optional top-level `bundledNam` array in either manifest layout. It
contains 1–256 entries, each with `path`, `bytes`, `fingerprint`, and `notices`.
An entry must match the exact fingerprint and length of a `nam-model` dependency
in an included recipe. Multiple stages or recipes can reference the same
model. Each model fingerprint and each model path may appear once.

Place the original `.nam` file under `models/` with a lowercase portable path.
Use letters `a`–`z`, digits, hyphens and underscores in each component. The
maximum indexed path length is 240 characters. Paths cannot contain Windows
device names, and the normal folder and ZIP bounds apply. Model files are
limited to 2 MiB each.

Include 1–16 indexed UTF-8 license notices per model. Each notice declares
`path`, `bytes`, and `fingerprint`. Store it under `licenses/` with the same
portable path rules, using the `.txt` extension and a maximum of 1 MiB per
notice. Models may share an identical notice declaration. Supply the notices
required by the model's redistribution terms. The pak fingerprint covers the
model and notice declarations, and each declared digest covers the original
file bytes.

For each active NAM stage, use a matching verified bundled snapshot when
available. Otherwise resolve the exact dependency from explicitly supplied
local inventory. The reference validator checks file identity. The NAM
runtime verifies the model format, processing profile and selected child when
preparing it. A matching capture and its notices travel with the pak across
hosts that support the stage.

The [synthetic packing fixture](https://github.com/4zeban/tonepak-reference/blob/main/examples/synthetic-bundled-nam.tonepak)
demonstrates exact-byte integrity, model-to-recipe binding, and notice
preservation. Its payloads are intentionally not playable model captures.
