# Cabinet IR dependencies and bundling

**Status:** exact declarations, device-free local matching and optional licensed
bundling. This is not plugin discovery, catalog access, audio rendering, or a resampler.

## Declaration and stage

A directly authored complete recipe MAY declare `dependencies`, an array of
1–16 exact cabinet IR requirements. Keys MUST be unique within the recipe;
every declaration MUST be used by a cabinet stage and every cabinet stage MUST
name a declaration in its own recipe. Adaptations inherit stage requirements
from their exact bases. External dependencies are distinct from the recipe's
authored `files`; they need no package-local authored-file mapping.

| Dependency field | Required value |
| --- | --- |
| `key` | Recipe-local ID. |
| `kind` | `cabinet-ir`. |
| `name` | Display name, at most 256 characters. |
| `fingerprint` | SHA-256 of the exact original WAV bytes. |
| `bytes` | Exact file length, 44 through 16777216. |
| `wav` | Exact `encoding`, `channels`, `sampleRate`, `bitsPerSample`, and `frames`. |
| `filenameHint` | Optional basename hint; never identity or authority to read a path. |

The current `wav` shape requires mono, 8000–384000 Hz, and 1–4194304 frames.
Encoding is `pcm` with 16/24/32-bit samples or `ieee-float` with 32-bit samples.
Every declared property must match. The file's raw digest remains decisive:
same filename, duration, and sample format cannot substitute for different bytes.
These declarations participate in the recipe fingerprint; host paths do not.

The new candidate type is `org.tonepak.cabinet-ir`, version `0.1-draft.1`.
It uses the existing stage ID/name/roles/explicit bypass fields and this exact
implementation shape:

```json
{
  "type": "org.tonepak.cabinet-ir",
  "version": "0.1-draft.1",
  "settings": {
    "dependencyKey": "cabinet-ir",
    "gainMilliDb": 0,
    "normalization": "none",
    "channelMode": "mono-per-channel"
  }
}
```

All settings are required; gain uses the existing -120000 through 24000 range.
Playback meaning is mono FIR convolution, independently per input channel,
using every authored coefficient in order and zero initial history, followed
by the authored gain. PCM samples are signed values divided by `2^(bits-1)`;
IEEE float32 samples use their stored numeric values. There is no normalization,
trimming, coefficient shifting, added clipping, cross-channel mixing, or implicit
resampling. The stage sample rate must equal the declared IR rate. Bypass passes
input unchanged. Numeric bit identity is not promised. This type's DSP is not
implemented by the reference validator, and matching its file does not establish
that a host can satisfy processing conditions. Existing gain types are unchanged;
current parameter edits still target inline/preset-backed gain stages only.

## Explicit host inventory

Normal validation, fingerprint calculation, and `--canonical` do **not** search
the host, inspect a filename hint, or require an external file to be installed.
They verify the package's structure, logical hashes, exact included bases, and
declaration/stage consistency. Both directory layouts support the same model.

For inventory matching, use `--resolve` with one selected `--tone ID` or
`--recipe ID REVISION`. Supply local files explicitly using repeated
`--candidate PATH`. The host-facing Python entry point is
`tools.external_ir.resolve_external_ir(document, reconstructed, selected, candidates)`;
obtain `document` and `reconstructed` with `load_directory()` and `validate()`.
Candidates are caller-authorized host paths, never package-provided paths.
No catalog, root scanning, network acquisition, or filename-based fallback runs.

Only dependencies on the selected resulting chain are resolved.
Unrelated included recipes cannot make a dry tone's inventory result fail.
Inherited stages retain derived `dependencySource` metadata identifying their
declaring exact base and local key. Stages retained in the chain are assessed
even when bypassed. This is external-inventory reporting, not full playability.

| Receipt status/reason | Meaning | CLI exit |
| --- | --- | --- |
| `met` / `matched-bundled-ir` | The pak supplies the exact validated WAV. | 0 |
| `met` / `exact-local-match` | A supplied regular file matches exact bytes, length, and WAV shape. | 0 |
| `unmet` / `missing-from-supplied-inventory` | Supplied paths are absent; no match in that explicit inventory. | 1 |
| `unmet` / `mismatched-in-supplied-inventory` | Existing supplied bytes or shape disagree. Candidate receipts distinguish them. | 1 |
| `unknown` / `no-local-inventory-supplied` | No authorized inventory was searched. | 3 |
| `unknown` / `inventory-incomplete-or-unsupported` | A candidate could not be read, exceeded bounds, or had matching bytes but unsupported WAV structure. | 3 |

Unknown is not a proven miss. An unmet result concerns only the explicitly
supplied inventory, not every file on the computer. If any candidate is an exact
match, that requirement is met despite other candidates. A selected complete
recipe with no external requirements is met without reading candidates. An
outline without inspectable declarations is unknown; the separate
[VST3 outline slice](vst3-dependencies.md) can report inventory status while
remaining an outline. Invalid packages exit 1; invalid CLI usage exits 2.

The reader hashes at most 64 regular candidate files, 16 MiB each and 64 MiB
total. It checks bounded little-endian RIFF/WAVE chunks and supports the PCM and
float widths above. RF64, RIFX, extensible WAV, multiple data chunks, and malformed
chunk/frame layouts are not inspected as supported IRs. It reads no audio device
and performs no sample rendering. Explicitly supplied symlinks resolve to their
targets; this is user-authorized host inventory, unlike package-local paths.
Use stable local files during inspection. Native Windows has not been tested.

## Synthetic external cabinet example

The example declares an exact synthetic cabinet WAV but does not embed it.
Supply the WAV from the separate bundled example as a host candidate:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#external-cabinet-ir).

Resolution reports the expected identity, actual digest and shape, reason,
and exact selected recipe. A missing file or same-named file with mismatched
bytes is not considered a match.

## Bundle an exact cabinet IR

Either manifest layout MAY include a top-level `bundledIr` array of 1–256
entries. Each entry supplies `path`, `bytes`, `fingerprint` (SHA-256 of the exact
original WAV bytes), and `notices`. The exact hash and length MUST identify
a cabinet-IR dependency declared by an included recipe. Each path and hash
MUST be unique in the array. A WAV can satisfy multiple stages or recipes.
The validator MUST confirm the RIFF/WAVE metadata agrees with **every**
matching dependency declaration, including inherited stages' owning recipes.

Paths MUST be under `irs/` with a literal lowercase `.wav` extension and
lowercase ASCII letters, digits, underscores or hyphens in each component.
Windows device names are prohibited. Each WAV is limited to 4 MiB.
Supply 1–16 indexed, nonempty UTF-8 redistribution notices under `licenses/`,
with the same path, byte count, digest and per-notice 1 MiB limit as
[bundled NAM](nam-model.md#bundle-the-capture). Identical notices can be shared.
All files count toward the existing 8 MiB indexed-input budget.

The pak fingerprint includes the complete declarations, but the unchanged
recipe dependency, stage settings (including normalization and gain), and recipe
fingerprint are identical whether the IR is bundled or external. Readers
supporting this extension MUST prefer a validated matching bundled WAV and
MAY look for an exact local match if no bundled match was declared. A missing,
corrupt, or mismatched declared bundle is invalid; it MUST NOT fall back silently
to a local file. A reader predating this optional field may reject that pak;
previously valid external-only paks are unchanged.

Bundled IRs are data, not native plug-ins. A host still applies its regular WAV
decoder and resource limits; it need not authorize native code execution merely
to use a validated WAV. `validate.py --resolve` reports a match as
`reason: matched-bundled-ir`, `source: pak` and a pak-relative `path`.

Try the [bundled synthetic cabinet example](https://github.com/4zeban/tonepak-reference/tree/main/examples/bundled-cabinet.tonepak) without supplying any local inventory:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#external-cabinet-ir).
