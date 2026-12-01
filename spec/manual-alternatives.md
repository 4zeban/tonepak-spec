# Tone curation: preferred recipe and manual alternatives

**Status:** implemented provisional manual curation, 2026-11-12. A tone offers
one preferred recipe and optional ordered alternatives for explicit selection.
Manual offers stay explicit. The later [ordered fallback slice](ordered-fallbacks.md)
provides separate opt-in automatic selection, without playback.

## Wire fields and exact scope

A tone keeps its existing local `id`, display `name`, and exact `preferred`
reference. It MAY additionally carry `alternatives`, an ordered array of 0–16
exact included recipe references. Each reference has only `id`, `revision`,
and `fingerprint`, using the same exact-reference rules as `preferred`.
Omission means no alternatives. The listing API presents omission as an empty
list; this does not normalize or change the logical fingerprint rules.

Each reference MUST name an included edition and match its fingerprint. Within
one tone, an alternative MUST NOT repeat the preferred edition or another
alternative. Several tones MAY independently offer the same recipe. Distinct
revisions of the same recipe MAY be separate choices; display names are not
identities. Alternatives need not be adaptations or related through ancestry.
The separate `fallbacks` array recommends automatic choices; manual alternatives
remain disjoint from it. Neither category promises compatibility by itself.

Curation is pak content. Changing the preferred reference, alternatives or their
order, a tone name, or curator credits changes the pak's logical fingerprint
and calls for a new pak revision. It does not modify the included recipes,
recipe fingerprints, authored bytes, toner credits, or ancestry. Copying exact
recipes into another curator's pak keeps those recipe identities intact.

## Public host and CLI workflow

After `load_directory` and `validate`, hosts can call
`list_tones(document)` and `select_recipe(document, tone_id=..., alternative=(id,
revision))` from the reference validator. `select_recipe` returns the included
recipe's `(id, revision)` key for existing reconstructed-chain checks. Omitting
`alternative` selects the preferred recipe. Direct `recipe=(id, revision)`
selection remains available for **any** included recipe, including unoffered
bases. These APIs require a validated document; they perform no inventory scan.

The CLI exposes the same flow:

| Command/argument | Meaning |
| --- | --- |
| `--list-tones` | Validate the pak, then emit all tone offers as JSON. |
| `--tone T` | Select T's preferred recipe for the requested check. |
| `--tone T --alternative ID REVISION` | Explicitly choose one of T's listed manual alternatives. |
| `--recipe ID REVISION` | Inspect any included edition directly, independently of tone offers. |

`--list-tones` is a standalone mode, separate from selected checks. Its receipt
has `scope: tone-offers`, the pak's exact identity, `automaticSubstitution` (false without any fallback recommendations), and ordered `tones`. Each tone has local `id`, display `name`,
`preferred`, `alternatives`, and separate `fallbacks`. Every choice includes recipe `name`,
`completeness`, and a `recipe` object with the full exact reference. Hosts MUST
use identity and edition fields to disambiguate equal names. A tone
recommendation, when supplied, is included as pak-owned guidance; the
[catalog view](catalog-metadata.md) separates it from authored metadata.

An alternative selection requires `--tone` and must be offered by that specific
tone. A wrong revision, unoffered included recipe, another tone's alternative,
or preferred recipe passed as an alternative is rejected; use the default for
the preferred choice. Invalid CLI selections exit 2. Invalid pak content exits
1 before listing or checking.

The selected edition flows into existing `--resolve` or `--check-types` logic,
with their unchanged dependency/type scopes and exit statuses. The same
selection path is shared with the separate explicit offline-render mode; this
curation slice does not execute it. These explicit checks do not choose a
different recipe when the requested choice is unmet or unknown. Automatic
selection is a separate opt-in mode. Listing offers also does not attest
compatibility. Selection never changes or rewrites the preferred reference.

## Working exchange

[The manual-choice example](https://github.com/4zeban/tonepak-reference/blob/main/examples/manual-alternatives.tonepak/tonepak.json)
re-curates the two exact recipes and original presets from the
[amp replacement exchange](https://github.com/4zeban/tonepak-reference/blob/main/examples/amp-replacement.tonepak/README.md).
Rowan offers `amp-tone` with Jules's Amp A preferred and Mira's Amp B adaptation
as a manual alternative. The copied recipes, their credits, and preset bytes
are identical to the original pak. Only curation and pak identity differ.

The amp types/class IDs and
[trusted inventory fixture](https://github.com/4zeban/tonepak-reference/blob/main/examples/amp-replacement-inventories/README.md)
are explicitly fictional. No plugin is loaded or sound algorithm executed.
From the repository root with the documented Python dependencies:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#manual-alternatives).

With only class B in the supplied inventory, the default preferred selection
reports class A `unmet`, exit 1. Explicitly selecting the alternative reports
class B `met`, exit 0. The explicit type check also reports `met`, exit 0.
The default remains preferred, even when the alternative can meet these checks.

Focused checks run listing and selection through both layouts, compare canonical
bytes, verify ordered offers and ambiguous names/revisions, reject broken and
duplicate exact references and cross-tone choices, preserve direct access to
unoffered bases, and prove curation changes do not modify recipes or credits.

| Logical object | Exact fingerprint |
| --- | --- |
| Preferred Amp A | `sha256:4661f07a4bb9a6a89abf933e1d707ad9812368b59ea5c8711839524d2b75474b` |
| Manual Amp B alternative | `sha256:a78cfe9f69657d44f053d03873be36a9927245f7327d46ff80179f7ffcab41b4` |
| Curated pak | `sha256:d014efa3bdd4c27220a970912edadc5573490f155afd046506710660aa505f55` |
