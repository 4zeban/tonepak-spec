# Complete a pinned outline through an adaptation

**Status:** implemented bounded completion path, 2026-11-12. A complete
adaptation MAY now pin either an outline or a complete exact base. Its
`completeness` describes the final reconstructed recipe, not the starting
status of its base. The original outline remains a separate included edition.

## Reconstruction and scope

Use the existing exact `base` reference and ordered stage edits; no special
completion operation, implicit defaults, or copied `stages` array is needed.
[Full replacement](stage-replacement.md) fills an abstract step by supplying
its entire concrete stage with the same ID and position. The author MAY also
use existing [add/remove/move operations](stage-edits.md). A parameter edit
cannot fill an abstract stage because it has no concrete supported target yet.

Intermediate chains MAY contain both abstract and concrete stages. The final
complete chain MUST contain 1–256 stages, and **every** remaining stage MUST
carry a structurally valid complete implementation. Replacing only one of two
abstract stages, or merely moving the untouched stages, MUST NOT establish
completion. The current validator rejects such a claim as `incomplete resulting
chain`. Exact references, targets, edit order, bounds, and ID rules remain
unchanged.

Replacement/add payloads own their settings and local file/dependency keys in
the adaptation, using the existing [authored-file rules](authored-files.md).
An abstract base stage's dependency keys do not implicitly bind its replacement.
The new payload MUST explicitly declare its own needs, even if it uses a local
key with the same spelling. Selected `--resolve` requirements come from the
final stages and their exact owners. A removed or replaced base requirement
is not forced into the descendant; an unaffected consumer would still retain
its requirement and owner.

The complete adaptation can itself be a base for further edits. Concrete stages
retained by such descendants preserve their existing settings and exact owner
bindings. Every included base keeps its original contents, completeness,
credits, references, and fingerprint. The ancestry still exposes both the
outline author and completing toner.

This bounded encoding still requires directly authored outline recipes to
contain only abstract stages. It does **not** introduce mixed direct-outline
wire objects or `kind: adaptation, completeness: outline` editions. Partial
completion can exist during one complete adaptation's ordered reconstruction;
publishing partial outline adaptations remains deferred. No processor or type
support is inferred from the complete label.

## Focused exchange

[The example](https://github.com/4zeban/tonepak-reference/blob/main/examples/outline-completion.tonepak/tonepak.json) includes
Jules's two-step `sketch-one` outline and Mira's separate complete adaptation.
Both have the stage IDs `amp`, `output-level` in that order. The outline
has no settings or implementations, and names fictional amp class A as its
starting choice.

Mira replaces `amp` with the full `org.example.completed-amp @ 1` fixture,
its own original preset and class B dependency. She replaces `output-level`
with `org.tonepak.gain @ 0.1-draft.1` explicitly set to `gainMilliDb: -6000`.
Only class B is required by the completed selection. The foreign amp and its
preset semantics are illustrative, not an implemented sound algorithm or
native plugin state. The [synthetic inventory](https://github.com/4zeban/tonepak-reference/blob/main/examples/outline-completion-inventory/README.md)
is a clearly labeled trusted-input fixture, not evidence of an installed amp.

With the documented Python dependencies, from the repository root:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#outline-completion).

The selected completion's external inventory and explicit type inventory both
return `met`, exit 0. Selecting `outline` with the same external inventory
returns `unmet` for its original class A. Its type check returns `unknown`,
exit 3, with `outline-has-no-complete-chain`; matching dependencies alone would
not turn that sketch into a complete recipe. Omitting the foreign amp from the
completed type inventory reports `unsupported-required-type`, exit 1. No check
loads a plugin or establishes playback.

Focused checks compare the outline alone, in the exchange, and after completion
reconstruction; assert exact credits, ID/order, hash, settings, and owner scope;
reject incomplete claims and bad exact references/targets; and exercise a further
parameter adaptation that keeps its concrete amp and dependency owner intact.

| Logical object | Exact fingerprint |
| --- | --- |
| Included outline | `sha256:a0f2e4bde05b96a0d155b1aa58561f0a2e5c54fbee78ebfcdb1f535230923ef9` |
| Complete adaptation | `sha256:8cdb7bc66d7729f2cb3be76f41de9f04b15623b20d82461f401a7edd3979901e` |
| Exchange pak | `sha256:2d31c786d9d097729f6ecefc007c279cc054fb6813fcf9ae771c2a0e8cbb6c3d` |
