# Bundled VST3 dependencies

This optional [directory draft 1](directory-profile.md) extension carries
redistributable VST3 bundles and their license notices in a folder or ZIP
Tonepak. It applies to both manifest layouts. Pre-extension readers can reject
the new field as unsupported. Existing pak and recipe fingerprints retain
their meaning.

## Manifest

A pak can supply a top-level `bundledVst3` array of 1–16 variants.

| Field | Meaning |
| --- | --- |
| `classId` | Exact 32-digit uppercase hexadecimal VST3 audio class ID as exposed by this module. |
| `version` | Exact version string from that audio class. |
| `target` | `macos-arm64`, `macos-x86_64`, `macos-universal` (both architectures), or `windows-x86_64`. The architecture refers to the host process. |
| `bundle` | Pak-relative path `plugins/<target>/<name>.vst3`. The name uses ASCII letters, digits, underscores and hyphens. |
| `files` | 1–128 declarations of regular files relative to the bundle root. This list supplies the entire tree available to the host. |
| `notices` | 1–24 declarations of nonempty UTF-8 notice files under the pak-relative `licenses/` directory, using lower-case ASCII paths and `.txt` extensions. |

Each file or notice declares `path`, exact raw `bytes`, and a `fingerprint`
of the form `sha256:` followed by 64 lower-case hexadecimal digits. Each
variant MUST match the authored or an explicitly accepted version of an
included recipe's VST3 dependency. The class/version/target tuple MUST be
unique. Multiple audio classes can share a module if their variants bind the
same bundle files and notices. A shared notice path MUST have identical
declarations everywhere it is used.

A macOS variant MUST index a nonempty `Contents/Info.plist`, the executable
`Contents/MacOS/<name>`, and every file the bundle needs, including any
signature files. A Windows x64 variant MUST index
`Contents/x86_64-win/<name>.vst3` and any required companion files. Native bundle
names and internal paths contribute to the pak fingerprint along with targets,
notices and their checksums. The recipe still declares its independent
class/version requirement and authored state. Changing a supplied build or
notice requires a new pak edition. A copied recipe retains its identity.

Full indexed paths use the portable [ZIP member path rules](zip-layout.md).
Windows device names are prohibited on all platforms for bundle and notice
paths. Files MUST be regular and paths MUST be free of links, case aliases and
file/directory collisions. Each bundle file can use up to 8 MiB, each notice
up to 1 MiB, and the existing 8 MiB total indexed input bound applies across
the whole pak. ZIP container and member limits still apply. Pack and unpack
carry the exact indexed bytes, including shared notices.

Curators MUST have redistribution rights for the exact binaries, their
dependencies and any packaged data. The manifest's collection terms apply to
curation. Each bundled build carries its own required license texts, copyright
notices and applicable source information. Matching fingerprints establish
integrity relative to the manifest. Trust in the publisher and authorization
to execute code belong to the host and its user.

## Playback

Reading, validation, packing and unpacking verify bytes without loading VST3
code. The reference renderer requires explicit `--bundled-vst3` authorization
and a host executable supplied by the caller. It selects the requested
recipe's exact VST3 class and prefers the authored version, then versions in
the order declared in `acceptedVersions`. For the same version it prefers the
macOS process architecture over the universal variant. Missing variants fail
without consulting installed plugins or fetching files.

The renderer writes only the selected variant's verified bundle files to a
private temporary directory. The native host checks the module's actual audio
class and exact version before creating a processor. The selected bundle is
removed after the host exits. The receipt identifies the pak, target, module
fingerprint, restored state and rendered output. The reference host loads
native code with normal process permissions. Only authorize a pak from a
publisher you trust.

## Stereo component-state profile

Version `0.3-draft.1` of `org.tonepak.vst3-component-state` uses the same
`dependencyKey` and `componentStateKey` as earlier versions. Its
`processing` object requires these fields.

| Field | Value |
| --- | --- |
| `mode`, `sampleFormat` | `offline`, `float32` |
| `sampleRate`, `blockFrames`, `warmupFrames` | 48000, 128, 4096 |
| `inputChannels`, `outputChannels` | 2, 2 |
| `auxiliaryBuses`, `eventBuses` | `inactive`, `inactive` |
| `latencySamples`, `tailSamples` | Exact post-activation counts in the ranges 0–16384 and 0–480000. |

Configure a fresh component for one stereo main bus in each direction.
Restore the verified component stream after setup and before activation.
Explicitly deactivate auxiliary audio and event buses. Activate the two main
buses and the component. Verify latency and tail, then start processing.
Process 4096 silent warmup frames, discard their output, and process the input
signal. Sample data is little-endian interleaved Float32 at the CLI boundary.
The reference renders exactly 16384 input frames, preserving sample positions
and the plugin's latency. Tail counts describe the plugin and do not extend
the output. This profile requires component-state restoration and leaves the
controller and editor unopened.

A `0.2-draft.1` [portable parameter stage](live-chains.md#portable-vst3-parameter-references)
compares its canonical class ID and exact authored version against the
normalized ID of a matching host-target bundle. Bundle declarations continue
to record the actual factory bytes of their own platform. In particular,
Windows COM-ordered factory bytes are converted to canonical GUID text for
matching a portable recipe, unless the dependency declares an exact
`windowsRawClassId`. A `0.2-draft.1` song-state dependency with this field
uses the same explicit Windows variant selection and the exact authored
version. Neither case rewrites the bundle declaration. A pak can
include separately verified variants for multiple targets; bundling does not
change the recipe or remove exact file verification and host authorization.
