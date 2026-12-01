# Add, remove, and move stages

**Status:** implemented bounded complete-adaptation edits, 2026-11-12. Together
with [full replacement](stage-replacement.md) and existing parameter edits,
these operations describe an ordered linear chain. They do not add routing
branches, outline-valued adaptations, audio execution, or inferred settings.
A complete adaptation MAY [start from an exact outline](outline-completion.md);
its final chain must be fully concrete.

## Edit and position fields

Every edit object has exactly the fields shown:

| `op` | Other required fields | Action |
| --- | --- | --- |
| `add-stage` | `stage`, `position` | Insert a full complete-stage object with a new local ID. |
| `remove-stage` | `stageId` | Remove the existing stage with this ID. |
| `move-stage` | `stageId`, `position` | Move the existing stage, preserving its full contents and owner. |

A `position` object has exactly **one** of these shapes:

| Position | Meaning |
| --- | --- |
| `{"at":"first"}` | Insert at the beginning. Works with an empty chain. |
| `{"at":"last"}` | Insert at the end. Works with an empty chain. |
| `{"before":"amp"}` | Insert immediately before the current stage with ID `amp`. |
| `{"after":"amp"}` | Insert immediately after the current stage with ID `amp`. |

The `stage` object uses the existing complete-stage schema, including exact
implementation type/version, full settings, explicit bypass, and optional
roles. There is no separate `stageId` field for an add; `stage.id` is the new
identity. Local IDs use the existing profile syntax and bounds. A remove has
no position or replacement payload; unknown or extra fields fail schema checks.

## Sequential reconstruction

Start with a copy of the exact base's reconstructed chain, then apply edits
in array order. Every target and anchor MUST exist **at that step**. A stage
added earlier can be an anchor or target of a later edit. A removed stage
cannot be targeted or used as an anchor. A move resolves its destination
against the chain with the moving stage excluded. Its before/after anchor
MUST NOT be itself. Moving a stage already first/last to that same boundary is
a valid no-op.

An added ID MUST be distinct from every ID in the initial inherited resulting
chain and every ID added earlier in this adaptation's edit sequence, including
IDs subsequently removed. Removing a stage does not free its ID for an add in
that sequence. Use `replace-stage` to preserve a continuing stage's identity;
use an add with a distinct ID for a new stage. These checks concern the current
inherited chain and edit sequence, not a global ID registry or unknown history.

The resulting chain MUST NOT exceed 256 stages at any step. The **final**
complete chain MUST contain at least one stage. A temporary empty chain is
valid: remove its last stage, then add a distinct stage at first/last. No audio
operation observes intermediate chains. The existing 1024-edit and 64-recipe
ancestry bounds remain unchanged.

An add uses the same materialization and local-key rules as a full replacement.
Its `files` and `dependencies` MUST be declared in the adaptation itself;
matching names in the base do not fulfill them. Adaptation declarations account
exactly for all its added and replacement payloads, even if those stages are
later removed/replaced. Their mapped bytes remain verified as authored content.
Moving a stage MUST preserve its settings and existing exact file/dependency
owners. Removing a stage removes only that effective consumer, not the included
base or a declaration shared with another consumer.

`--resolve` reads requirements reached from the selected **final** chain. A
removed-only dependency is no longer required for that selection; a shared
dependency remains required through any retained stage. `--check-types` likewise
uses only final stages. Integrity validation still verifies all included bases,
credits, references, and indexed authored bytes. Neither selected check is a
playback verdict. Both storage layouts use these same reconstruction rules.

## Concrete exchange

[The runnable fixture](https://github.com/4zeban/tonepak-reference/blob/main/examples/stage-edits.tonepak/tonepak.json) starts with
Jules's exact base:

```text
input-gain → old-amp → shared-stage → output-gain
```

Mira's adaptation performs three edits:

```json
[
  {
    "op": "add-stage",
    "stage": {
      "id": "new-amp",
      "name": "New Amp",
      "bypass": false,
      "implementation": {
        "type": "org.example.new-amp",
        "version": "1",
        "settings": {"presetKey": "amp-preset"},
        "fileKeys": ["amp-preset"],
        "dependencyKeys": ["new-amp"]
      }
    },
    "position": {"after": "input-gain"}
  },
  {"op": "remove-stage", "stageId": "old-amp"},
  {"op": "move-stage", "stageId": "shared-stage", "position": {"at": "first"}}
]
```

The final order is exactly:

```text
shared-stage → input-gain → new-amp → output-gain
```

Only the old amp requires fictional class A. Both the old amp and shared stage
consume base-owned class C, so C survives through the moved shared stage. The
added amp owns its original small preset and class B declaration in Mira's
adaptation. Types, A/B/C class IDs, preset semantics, and
[inventory assertions](https://github.com/4zeban/tonepak-reference/blob/main/examples/stage-edits-inventories/README.md) are
explicitly fictional test data. No native state, plugin loading, or amp DSP is
implied.

With the documented Python dependencies, run from the repository root:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#stage-edits).

| Explicit synthetic inventory | Base selection | Adapted selection |
| --- | --- | --- |
| A + C | `met`, exit 0 | `unmet` for B, exit 1 |
| B + C | `unmet` for A, exit 1 | `met`, exit 0 |
| B only | `unmet` | `unmet` for retained shared C, exit 1 |

The checks compare base reconstruction alone, in the exchange, and afterward;
assert identical base objects/credits/fingerprint and moved-stage ownership;
exercise sequential anchors and parameter/replacement edits on a new stage;
and reject collisions, removed/missing targets or anchors, self-anchors,
ambiguous positions, undeclared added-stage keys, final empty chains, and the
intermediate upper-bound violation.

| Logical object | Exact fingerprint |
| --- | --- |
| Included base | `sha256:46271e774c6124bbc07a1e0d75f5115f01a226189958e1b13618ad37f1d649e3` |
| Adaptation | `sha256:991ff872f88e40e21bd504d3e1eca7ed2e3e99defda2913bc824323d43efa788` |
| Exchange pak | `sha256:d229ad6992194d05f6c62891333d56bd52f7d47938469873c24a5f4e49076227` |
