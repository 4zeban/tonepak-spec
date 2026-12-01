# Creator-local paths and distribution

Authoring and distribution have separate boundaries. Authoring tools can use
local paths to locate installed gear, source presets and capture logs. For a
shareable Tonepak, authors and exporters **MUST NOT** serialize creator-local
paths, usernames derived from those paths, or capture logs/receipts. Indexed
paths point inside the archive. A `filenameHint` is only a portable basename
hint, never a host path or permission to read one. Use stable IDs, exact
digests and public attribution where appropriate. Author names intentionally
supplied for attribution are not local-path metadata.

This guidance also applies to paths embedded in binary payloads. Some plug-ins
include local preset paths in captured component state. Formats can contain
offsets, lengths, checksums, or
actual resource references. A generic writer MUST NOT edit opaque bytes to
remove them. Use a vendor-supported portable capture or a format-aware process
whose new state is recaptured or requalified, or keep that capture local and
do not distribute it. Any change to captured bytes requires new exact-byte
declarations and the affected recipe and pak editions. Checking a pack does
not modify the package or its fingerprints, and old captures remain readable.

Run `python3 tools/validate.py my.tonepak --check-privacy` to check an existing
archive or folder. To check while packaging, use
`python3 tools/pack.py source output.tonepak --for-distribution`. These checks
look for recognizable home-directory and file-URL patterns in indexed text
and binary data, including common UTF-16 encodings, and report only the member
names. The archive audit also rejects unindexed files and ZIP comments, which
are not inspected as package payloads. They are a guardrail, not proof of privacy: compression internal to a
binary, other path spellings, and embedded personal data can evade detection.
Review intended public metadata, notices, and binary capture provenance.
The default pack and validate operations still support local archival workflows.
