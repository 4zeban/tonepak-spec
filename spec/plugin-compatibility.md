# Pre-download plug-in compatibility

The first compatibility slice lets a catalog describe what each offered tone
needs and a host compare those requirements with facts it already has. The
[compatibility schema](../schemas/tonepak-plugin-compatibility-draft-1.schema.json)
defines separate draft JSON documents for the summary, authoring evidence, and
host inventory. None is a required file in a Tonepak. The summary can be
derived in memory from a pak, without detached evidence. The first processor
format is VST3. See [compatibility outcomes](compatibility.md).

## Publish and verify a summary

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#plugin-compatibility).

`summarize` validates the archive or directory and reconstructs the effective
chain for each offered recipe. The summary carries its exact pak reference and
one exact recipe reference per preferred choice, fallback, or manual
alternative. One recipe entry can serve multiple offers. Each entry describes
optional recipe discovery labels and only active plug-in stages, in chain
order, with their declaring dependencies,
processing requirements, and any applicable component-state digest or required
module digest. The ordered fallback and manual alternative lists keep their
meaning as defined in [ordered fallbacks](ordered-fallbacks.md).

Use `verify` after download to compare the summary's archive-derived fields
against fresh reconstruction and the exact pak and recipe fingerprints. It
also checks the placement of feature claims on the offered stages. The
accuracy and authority of a detached feature claim depend on its source.
Hosts should consume such claims from their trusted catalog or authoring
workflow. File paths, executable loading, and native preparation belong to
the local host.

## Separate authored gear from detached evidence

The summary projects any [authored gear](compatibility.md#authored-gear)
unchanged as `authoredGear`. The existing `features` field carries
optional **detached** claims (unknown if absent). Verification recomputes
`authoredGear` and discovery labels from the pak; a matching summary only
establishes the placement, not the truth, of detached claims.

A host decides whether to trust detached evidence. The reference matcher
assumes evidence passed to it is already accepted by the caller. A complete
authored list takes precedence. With a partial authored list, accepted
evidence can add requirements but cannot remove any authored requirement.
Detached complete coverage only completes such a list if it includes every
authored required ID. Preserve both inputs for inspection; a new observation
does not revise the recipe.

## Describe detached gear evidence

The optional `tonepak-feature-evidence-draft-1` input binds an identified
source's requirements to the **effective offered recipe fingerprint** and
an active stage ID with a single plug-in dependency. Bind observations again
for a new recipe edition, even when a stage ID is reused. Feature IDs are
case-sensitive, scoped to the processor class, and portable across installs.
Use stable identifiers shared with the source that reports local availability.
The source label records the origin claimed by the producer.

| Coverage | Meaning |
| --- | --- |
| `complete` | The evidence covers every additional feature required by the effective stage. `required: []` explicitly records a verified empty list. |
| `partial` | The listed features are required. The evidence may omit others. Even an empty partial list leaves the result unknown. |
| `unknown` | The reference tool has no feature evidence. It emits this for an opaque capture without an evidence record. |

An exporter with access to the effective preset can report the gear after
overrides. The same requirements can be checked against the stock edition and
against a particular installation with individually unlocked gear. A vendor's
edition name or a successful render alone supplies insufficient evidence for
the list.

## Compare against a host inventory

The host supplies `tonepak-compatibility-inventory-draft-1` from a current,
trusted snapshot for its installation and execution context. `coverage` is
`complete` when it covers all eligible installs and `partial` when an install
could be missing from the snapshot. `verified` records the host's confidence
in the class identity and any present class version from the named source.
Each same-class installation has its own entry. Its `features` can report
available and unavailable IDs. With complete feature coverage, an omitted ID
is unavailable. With partial coverage, an omitted ID is unknown. Hosts supply
authorization facts only while their observations remain current.

The matcher uses the same [class ID context, version, and digest
rules](vst3-dependencies.md#trusted-host-inputs) as selected dependency resolution.
Version strings are opaque. An observed version outside a declared set is
`unmet` for that candidate, not proof it could never work under a local override.
Missing version evidence stays `unknown`. An explicitly accepted version can
satisfy a declared version set. Existing
initial live-state, song-state, and portable parameter types declare the stricter
`authored-version-only` policy. A stage with a module digest requires a matching
host digest. Each candidate must satisfy the version, module, and feature checks
using facts from that entry.

The optional `processing` inventory describes a host's chosen processing
profile. `pluginBlockFrames` lists the plug-in setup maxima the host can use.
At least one must satisfy an authored maximum, set, or inclusive range. The
hardware callback size is outside this field. The matcher also checks declared
mode, rate, sample format, audio and event-bus counts, nonzero stage latency
against `maximumLatencySamples`, and declared unbounded tails against
`acceptsUnboundedTail`. For stereo component-state profiles declaring bus
activation policy, `auxiliaryBuses` and `eventBuses` describe the chosen
configuration; absent evidence is unknown and a conflicting policy is unmet.
Finite tail counts, preferred maxima, and offline warm-up lengths are
preserved as authored preparation facts. The inventory comparison does not
measure or verify a plug-in's observed tail or warm-up behavior.

`check` reports `met`, `unmet`, or `unknown` for each assessed recipe and its
plug-in checks, with reason codes. Any known unmet requirement makes the recipe
unmet. Otherwise incomplete facts leave it unknown. A compatible candidate can
satisfy a stage even when other installed candidates are untested. `met` covers
the declared plug-in requirements in the supplied snapshot. Prepared playback,
external assets, and actual state recall need their own checks. The command
reports every offer and exits successfully when the comparison runs, including
when individual recipes are unmet or unknown.

The [shared fixture summary](https://github.com/4zeban/tonepak-reference/blob/main/examples/plugin-compatibility/summary.json)
and [stock inventory](https://github.com/4zeban/tonepak-reference/blob/main/examples/plugin-compatibility/stock-inventory.json)
use fictional processors. Run the commands above to compare a known unavailable
feature (`unmet`), an explicitly empty requirement list (`met`), and a partial
requirement list (`unknown`). The dry gain recipe has no plug-in requirements
and is offered as a manual alternative.

## Project a stock edition catalog view

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#plugin-compatibility).

Use an inventory for one named stock edition or edition snapshot with at most
one entry per class. The report uses the gear facts from a verified matching
class and version. It returns `stock-tier-match` when all applicable feature
requirements are known and included, `additional-gear-required` when the stock
snapshot establishes a missing feature, and `unknown` when the evidence is
incomplete. Recipes without plug-in requirements are listed as
`no-plugin-requirements`.

Use the ordinary `check` command with a user's installation snapshot to check
individually unlocked gear. The catalog view describes the named stock
snapshot. Local executable bindings, processing, and authorization still use
their respective host checks.
