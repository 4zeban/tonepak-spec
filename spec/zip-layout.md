# Bounded ZIP representation of a Tonepak

**Status:** implemented bounded container slice, 2026-11-12. A folder and a
ZIP `.tonepak` can carry either existing portable layout, with identical
logical recipes, pak identities, authored-byte verification, and host offers.
No general extraction, execution, new logical format identifier, or new
fingerprint rule is introduced. A focused editable-folder command materializes
only validated indexed bytes, as specified below.

## Layout and public entry points

Archive paths are relative to the pak root. One recognized entry point MUST be
at that root:

```text
night-signal.tonepak          # ZIP file, not a directory
└── tonepak.json
```

```text
night-signal-split.tonepak    # ZIP file
├── manifest.yaml
└── recipes/
    ├── album-level.json
    └── chorus-level.json
```

A wrapper directory containing these files is not auto-unwrapped. Both entry
points together remain ambiguous and invalid. The `.tonepak` suffix is a
convention; the CLI detects a directory versus a regular ZIP file rather than
trusting its extension. Non-ZIP files fail cleanly.

The normal CLI accepts either container for validation, canonical output,
fingerprints, tone listing, catalog metadata, and the existing selected checks.
The host API `load_pak(path)` does the same. The older `load_directory(path)`
remains folder-only and keeps its existing behavior. Both feed one shared
manifest/recipe/resource/preview loader and the same logical validator.

Only indexed files are decoded or read as payload bytes. Safe extra
entries are not implicit resources and do not affect logical identity. The
reader examines **all central-directory metadata**, including unindexed entries,
for archive safety and aggregate limits; it does not decompress unindexed
payloads. It never extracts a member, creates member paths, fetches resources,
or invokes package content.

## Bounded path and member intake

This slice supports ordinary single-disk ZIPs using stored or deflate members.
ZIP64, self-extracting prefixes, concatenated archives, trailing payloads,
encryption, and other compression/version features are rejected. Normal
archive comments and explicit directory entries are allowed within bounds.

Every member name MUST be at most 240 characters and use ASCII letters,
digits, `_`, `-`, `.`, and `/` separators. Absolute/drive paths, backslashes,
empty components, `.`/`..` components, trailing dots, NUL truncation, and
non-ASCII names are rejected. Directory names have one trailing `/`. Indexed
recipe and authored-file names must additionally satisfy their existing stricter
profile grammars; an archive cannot bypass those manifest path rules.

Duplicate member paths, case-colliding paths/components, file/directory
conflicts, symlinks/reparse markers, and special-file entries are rejected,
even when unindexed. A manifest or indexed member must be a regular file.
Sharing one explicitly mapped resource path remains valid: it is read once
and checked against each exact owning recipe declaration. Reading one entry
as separate indexed files is rejected as a file alias, consistent with folders.

| Limit | Value |
| --- | --- |
| ZIP container bytes | 16 MiB |
| Central-directory metadata | 1 MiB, checked before constructing member records |
| Members, including explicit directories/unindexed entries | 1024 |
| Sum of advertised uncompressed sizes, including unindexed entries | 16 MiB |
| Each indexed manifest, recipe, or authored file | 1 MiB, declared and actual read bounds |
| Each explicitly indexed [preview WAV](recipe-previews.md) | 4 MiB; no change to total distinct indexed bound |
| Each explicitly indexed [cabinet IR WAV](external-cabinet-ir.md#bundle-an-exact-cabinet-ir) | 4 MiB; each notice is bounded to 1 MiB |
| Each explicitly indexed [NAM model](nam-model.md#bundle-the-capture) | 2 MiB; each notice is bounded to 1 MiB |
| Each explicitly indexed [VST3 bundle file](bundled-vst3.md) | 8 MiB; each notice remains bounded to 1 MiB |
| Total distinct indexed bytes | 8 MiB, matching folder intake |
| Remaining recipe/schema/path limits | Unchanged |

The archive is opened read-only as a regular file, with a pre-open type check
and a descriptor check. Nonregular inputs such as FIFOs fail before a blocking
read. Indexed reads are bounded, size-checked, and checked by the ZIP reader's
CRC handling; malformed local headers, truncated streams, or bad CRCs fail
intake. Recipe/pak logical fingerprints and raw authored-file digests are still
verified independently afterward. A CRC or archive checksum is not a logical
recipe identity.

The selected container should remain stable during reading. No extraction
race is possible because extraction is absent; this is not a general archive
repair tool or an attestation about arbitrary ZIP features. The portable
implementation uses Python's standard library and was exercised locally on
macOS; native Windows ZIP behavior was not run in this slice.

## Unpack to a new editable folder

Use the focused unpack command with an existing ZIP and a new folder path:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#zip-layout).

Choose existing parent directories appropriate to your platform. The new folder
need not have a particular suffix. The writer API is
`unpack_archive(source, output)` in `tools/unpack.py`. A folder source is not
accepted by this command; use it for a ZIP representation. An existing output
of any kind, including an empty folder or a dangling link, is never reused or
overwritten.

The command first loads and validates the ZIP with opt-in original indexed-byte
capture, using all the reader's safety and resource limits. Only then does it
reserve the destination by an exclusive directory creation. It materializes
only the original entry point and declared indexed files, including authored
bytes, previews, and VST3 bundle files and notices,
with the same relative paths and exact bytes. It does not call general-purpose
ZIP extraction, restore archive permissions/links, or copy unrelated members.
Single-file and split layouts stay unchanged. Finally, it reopens the folder
through normal safe intake and compares logical content, reconstructed chains,
authored bytes, and every original indexed file before reporting success.

Directory creation and file creation are exclusive. A destination created by
a racing process wins and is left untouched. New files use ordinary editable
permissions subject to the user's umask. There is no hard-link, native rename,
or special filesystem requirement for unpacking. On Windows, requested indexed
path components such as `con.json`, `nul.bin`, `aux/`, `com1/`, and `lpt9.bin`
are rejected before materialization because Win32 reserves device names even
with extensions. This write-specific check does not change read-only archive
acceptance or impose those names on non-Windows filesystems. The predicate is
exercised portably; native Windows materialization has not been run.

The destination is visible while it is populated; success is the receipt, not
mere folder existence. On handled write or verification failures, cleanup
removes only paths this invocation created and still recognizes. It never
recursively deletes a tree. Unexpected user entries or changed identities are
preserved; if they prevent safe cleanup, the error identifies the retained
output so the user can inspect it or choose another destination. Ordinary
failures without interference remove the partial folder and permit a retry.
An abruptly terminated process can leave an in-progress folder.

Output directories must remain stable while the command writes/verifies them.
It checks created component identities and rejects observed links/reparse
points, but it is not a sandbox against an adversary concurrently replacing
the tree. Wait for completion before editing the new folder. No success is
reported for a failed or unverified materialization.

Success exits 0 with a JSON receipt containing the editable folder path, exact
pak/all recipe references, and included relative paths. Failure exits 1 with
`NOT UNPACKED`. This operation creates no plugin instance, device, or new
recipe revision. Once you edit authored content, follow the existing
[hand-editing identity rules](hand-editing.md).

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#zip-layout).

Focused checks invoke archive → editable folder → pack → reopen through real
CLI commands for both Night Signal layouts and a mapped-file example, asserting
identical pak and all recipe fingerprints, original bytes, and host listing.
They also exercise unsafe/invalid inputs, existing and racing destinations,
partial writes, verification failures/retry, nonrecursive cleanup retaining
unrelated user data, and the Windows device-name guard.

## Package a valid folder

Use the focused writer command, with a new output path in an existing directory:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#zip-layout).

Choose your platform's temporary/output directory if it differs from `/tmp`.
The output must have the `.tonepak` suffix and not already exist (including a
directory or dangling link). A fresh output inside the source folder is allowed:
all indexed reads and source validation finish before staging starts, so neither
the output nor staging files can include themselves. There is no force,
overwrite, extraction, or general-purpose archiving mode. The writer API is
`pack_directory(source, output)` in `tools/pack.py`.

The writer uses existing safe folder intake with opt-in raw indexed-byte
capture. It validates that snapshot and writes **only** the original entry
point and declared indexed files, including previews, bundled NAM models,
bundled cabinet IRs, and bundled VST3 assets.
It preserves their relative paths and exact bytes. Single-file input stays
single-file, and split input keeps its original YAML and recipe side files.
Unlisted notes, unrelated files, directory metadata and source filesystem links
are not included. Shared
mapped resource paths are written once. Ordinary host reads do not retain raw
manifest/recipe snapshots; they remain as lean as before.

A private temporary directory beside the destination holds the staged ZIP. The
writer reopens it through the same bounded ZIP intake, validates it, and compares
logical content, reconstructed chains, authored bytes, and every indexed path's
original bytes against the validated source snapshot. It never rereads source
files to populate the archive. A source edit after capture therefore cannot
slip unvalidated content into the output; the archive represents the validated
snapshot, not a claim that the folder remained unchanged afterward.

Only after successful verification is the completed archive published by an
exclusive same-filesystem hard link. This requires filesystem hard-link support
(such as ordinary local NTFS/APFS filesystems); an unsupported operation fails
without a copy fallback. Existing output paths, including a competing writer's
path created during packaging, are never replaced. Write/validation/publication
failures create no partial final archive; temporary staging is cleaned up. Source
and destination directories should remain stable while reading/publishing. This
is process-safe publication, not a power-loss durability protocol.

Success exits 0 and prints a JSON receipt with the output path, exact pak and
all recipe references, included entry paths, archive size and physical SHA-256.
Failure exits 1 with `NOT PACKAGED`. Validation and metadata do not require any
plugin or device. Compression/container bytes may vary without changing logical
identity. The command is exercised locally; native Windows publication was not
run, and filesystems without hard-link support intentionally fail closed.

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#zip-layout).

The writer checks invoke the real command for both Night Signal layouts and a
mapped-resource split example, compare exact recipe/pak identities and original
bytes, exclude unrelated files, reject invalid sources/conflicting outputs, and
exercise source changes after validation plus write/verify/publication failures.
The focused checks compare both Night Signal layouts in stored/deflate archives
against their folders: complete recipe hashes, pak hash, reconstructed chains,
canonical bytes, normal validation, listing, and selected type checks. They
also compare mapped preset bytes and catalog ownership in both layouts and
reject modified/missing mapped bytes, unsafe/ambiguous members, corruption,
encryption, unsupported compression, nonregular containers, and resource-budget
violations without extraction.

Night Signal's pak fingerprint remains
`sha256:92cf53d8cfc3876c4c504f19f1feb4dcfe83a4d4f45e4c980c75c9cecf2cd871`.
Its exact complete recipe fingerprints remain:

- Album Level: `sha256:d2f050d0b5031bd1a2cd814bee8e3fac01fec657abf91e9b0b0b0399ae701f14`
- Chorus Level: `sha256:45d164129f680d2394f96f9b6e21897665ca09bf294ca6b5f4e7e76d8e1d0d4d`

Repacking with different compression or member order preserves these logical
identities. Physical archive bytes can differ.
