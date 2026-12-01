# Optional curator-owned recipe preview WAV

**Status:** implemented provisional slice, 2026-11-13. A pak MAY supply one
preview for any exact included recipe revision, independently of tone offers,
recipe completeness, player types or plugin availability. A preview is a
curator-provided example recording, not an executable stage, dependency, proof
of sonic equivalence or a guarantee of an identical result for another input.
No decoder playback, plugin loading or audio device is needed to read it.

## Current wire form

Both `tonepak.json` and the split `manifest.yaml` MAY contain `previews`, an
ordered array of 1–256 entries. Omit the field when there are no previews.

| Field | Requirement |
| --- | --- |
| `recipe` | Exact included `{id, revision, fingerprint}` reference. |
| `mediaType` | Exactly `audio/wav`. |
| `bytes` | Exact original WAV byte count, 1–4194304. |
| `fingerprint` | `sha256:` plus 64 lowercase hex digits, over all original file bytes. |
| `path` | Storage-relative safe indexed `.wav` path, at most 240 characters. |
| `redistribution` | Optional existing terms declaration; absence means unspecified. |

There MUST NOT be two preview entries for the same exact recipe. Different
recipe editions MAY share one path when the same verified WAV satisfies each
declaration. Reading/hash/WAV inspection is deduplicated per physical mapping
within validation or catalog inspection, while every declaration is checked.
Names never resolve a preview, and a preview for a base is not automatically a
preview for its adaptations. Unknown fields are rejected in this provisional
encoding. The recipe object never contains the preview or its storage path.

A safe preview path consists of lowercase ASCII letters, digits, `_` and `-`
in nonempty components separated by `/`, ending in `.wav`. Absolute paths,
`.`/`..`, backslashes, links/reparse points and file aliases are handled by the
same bounded indexed intake as recipes and authored files. No hint, URL or
network lookup is supported.

## Identity and curation

The recipe and its exact fingerprint are unchanged when a preview is added,
replaced or removed. `previews` is pak-owned curation: its exact recipe reference,
byte count, raw-byte fingerprint, media type, optional terms and array order are
included in the logical pak fingerprint. A curator changing these values MUST
issue a new pak revision and fingerprint under the existing edition rules.

Only each preview's `path` is excluded as physical storage. Moving the same
preview and updating that path preserves both recipe and pak logical identity,
just as repacking does. An old pak with no preview field retains its original
fingerprint. Preview absence does not affect recipe validity, type checks,
dependency checks, fallback selection or playback eligibility.

## Bounded WAV profile and reader

A preview MUST be a complete little-endian RIFF/WAVE with matching RIFF extent,
one `fmt ` chunk and one nonempty, whole-frame `data` chunk. Extra ordinary
metadata chunks are retained byte-for-byte, within 1024 total chunks. The
supported format chunk is 16 bytes, or 18 with zero extension length. Supported
samples are uncompressed PCM16/24/32 or IEEE Float32, mono/stereo, at a rate from
8000 through 384000 Hz. Byte rate and block alignment MUST match the format;
Float32 samples MUST be finite. Compressed, extensible/RF64/RIFX, multiple data
chunks, inconsistent extents, truncated chunks and partial frames are refused.
There is no resampling, normalization, sample conversion or duration rule.

The reference reader grants **only indexed preview entries** a 4 MiB per-file
allowance. Manifest, recipe and authored-file limits stay 1 MiB; total distinct
indexed input stays 8 MiB and ZIP intake retains its existing 16 MiB limits.
The allowance cannot be obtained merely by giving another resource a `.wav`
name. ZIP pack/unpack preserve original preview bytes and storage layout using
the same validated indexed snapshots. Unindexed WAVs are not previews.

`tools.validate.load_pak(path)` reads either folder layout or ZIP. After normal
validation, `catalog_view(document, reconstructed)` lists previews under
`curation.previews`, with exact recipe references and inspected WAV shape.
They are separate from `recipes[*].authoredMetadata`. `preview_bytes(document,
exact_reference)` validates the package and returns original verified bytes, or
`None` when that included recipe has no preview. A nonexact reference is an
error. No installed plugins or player inventory are consulted.

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#recipe-previews).

The focused preview CLI selects a tone's preferred recipe or a direct included
ID/revision; it reports the full exact reference. Omit `--output` to inspect.
Exit 0 means available; 3 means this valid recipe has no preview; 1 means an
invalid package or failed operation. Output publication refuses existing files,
uses private same-filesystem staging plus an exclusive hard link, and requires
filesystem hard-link support. It cannot overwrite or leave a partial preview.
It retrieves bytes only; it does not play the recording or auto-select a recipe.

## Worked authoring workflow

Start with a fresh editable **split-layout** copy, preserving the previous
archive. Pick the package-local tone `mixed` and put your WAV in a new indexed
location. The following example changes pak curation only. Use the spec's
installed Python requirements and run it from the checkout root:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#recipe-previews).

```python
from pathlib import Path
import yaml
from tools import validate as profile

folder = Path('/absolute/new-editable')
wav = Path('/absolute/your-preview.wav')
document = profile.load_pak(folder)
profile.validate(document)
key = profile.select_recipe(document, tone_id='mixed')
recipe = next(r for r in document['recipes'] if profile.recipe_key(r) == key)
with wav.open('rb') as source:
    data = source.read(profile.MAX_PREVIEW_BYTES + 1)
profile.preview_shape(data)  # Reject malformed/oversized WAV before writing.
reference = {k: recipe[k] for k in ('id', 'revision', 'fingerprint')}
entry = dict(recipe=reference, mediaType='audio/wav', bytes=len(data),
             fingerprint=profile.file_fingerprint(data), path='previews/mixed.wav')
(folder / 'previews').mkdir(exist_ok=True)
with (folder / entry['path']).open('xb') as output:
    output.write(data)
document['previews'] = [entry]  # This worked example curates one preview.
document['revision'] = 'preview-edition'
document['fingerprint'] = profile.fingerprint(document)
path = folder / 'manifest.yaml'
manifest = yaml.safe_load(path.read_text())
manifest.update(previews=document['previews'], revision=document['revision'],
                fingerprint=document['fingerprint'])
path.write_text(yaml.safe_dump(manifest, sort_keys=False))
profile.validate(profile.load_pak(folder))
```

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#recipe-previews).

For a single-file folder, set the same optional `previews` field in
`tonepak.json` and update its pak revision/fingerprint. Recipe objects, recipe
files and their exact tone/base references remain unchanged in either layout.
Preview terms are a supplied declaration only; unspecified terms do not imply
redistribution permission. No preview license is inferred from recipe/plugin
availability or chosen by this implementation.
