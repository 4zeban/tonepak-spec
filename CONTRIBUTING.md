# Contributing to the Tonepak spec

Start with the [reader guide](docs/index.md). Keep the agreed semantic model
separate from provisional storage rules and proposals. Version new processing
contracts or encodings explicitly; do not silently change existing recipe
identity, playback meaning, or fingerprint rules.

Changes that affect serialized data belong in the relevant format rules and
schemas here. Put runnable examples, fixtures, and conformance tests in
[tonepak-reference](https://github.com/4zeban/tonepak-reference). When changing schemas, update the
reference pin and run its tests against the same revision. Include a minimal
example and the expected and observed behavior in a format report.

Original contributions are covered by the [repository license](LICENSE).
