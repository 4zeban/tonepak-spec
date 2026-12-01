# Curator-ordered known-compatible fallbacks

**Status:** implemented bounded inventory-based host selection, 2026-11-12.
This provisional policy selects an exact recipe from a package-local tone.
It never probes, loads, renders, or plays a plugin. It does not promise actual
playback or infer permissions from availability.

In this document, “known compatible” means an inventory match **within the
declared checks of this selector**, not a prepared route. The selector checks
stage type support and external dependency identity, including stage-specific
version and any executable digest pin; it does not assess
authored or detached gear, native trust, or actual preparation. See
[compatibility outcomes](compatibility.md) for what a playback host can
report once it has done those additional checks.

## Wire contract and listing

A tone MAY carry `fallbacks`, an ordered array of 0–16 exact included recipe
references. Every reference has exactly `id`, `revision`, and `fingerprint`.
Omission or an empty array supplies no automatic substitution recommendation.

The three offer categories are distinct:

| Field | Purpose |
| --- | --- |
| `preferred` | Default authored choice; use it automatically when known compatible. |
| `fallbacks` | Curator order for automatic substitution among known-compatible editions. |
| `alternatives` | Manual choices only; never automatic candidates. |

A tone MUST NOT repeat an edition within or across these categories. Exact
inclusion/fingerprint checks apply to every reference. Different tones MAY offer
the same edition independently. Fallbacks need not be adaptations or related
through ancestry. Changing their order or membership changes curation and the
pak fingerprint, not recipe content or toner credits.

`--list-tones`, `list_tones`, and the catalog's `curation` section show separate
ordered `fallbacks` and manual `alternatives`, each with names, completeness,
and full exact recipe references. The existing `automaticSubstitution` field
is true if at least one tone declares nonempty fallbacks; it identifies the
presence of curator recommendations, not an executed selection. Packages
without fallback offers still report false. Each tone's own array determines
whether that tone offers fallbacks.

## Bounded compatibility policy

The new `select_tone(document, reconstructed, tone_id, ...)` host function and
`--auto-select --tone T` mode apply the following policy to a validated pak:

1. Assess the preferred recipe from supplied inventory evidence.
2. If it is known compatible, select it and stop.
3. Otherwise assess listed fallbacks in curator order. Select the first known
   compatible fallback and stop, including when the preferred status is unknown.
4. If none qualifies, select nothing. Expose manual alternatives for an explicit
   user choice; never add them to the automatic candidate set.

A known-compatible candidate MUST be complete and have **both** existing checks
`met`: exact player type/version support and all effective-chain external
dependencies. Verified package-authored bytes and normal reconstruction already
passed integrity validation. These checks retain their distinct receipts and
scopes:

| Evidence | What it establishes |
| --- | --- |
| `check_types` with explicit `supported` type/version inventory | The requesting player's declared support for all resulting stage types. |
| `resolve_dependencies` with explicit trusted metadata/IR candidates where required | Matches for all resulting external requirements, including their exact owners. No external requirements is vacuously met. |

Known-unmet evidence makes a candidate `unmet`; otherwise missing, unsupported,
or unverified evidence makes it `unknown`. Only all-met, complete candidates
are eligible. An outline with matching dependencies remains unknown for complete
playback instructions. A matched plugin version alone cannot establish stage
support, and a supported stage type alone cannot establish its plugin/IR match.
Neither an unknown candidate nor a bare manual alternative is a fallback match.

Evidence is bounded by the existing readers and at most 17 automatic candidates.
It describes declared compatibility at this point in the supplied inventory,
not successful plugin preparation, licensing/gear entitlements, or measured
sound. Treat explicitly supplied local inventory files as stable during a
selection; the existing metadata reader may read them while assessing each
candidate. No filesystem discovery or native plugin probe is performed.
Later candidates are not assessed after a match is found. Missing/incompatible
preferred binaries are never loaded to decide whether a fallback can be used.

## CLI and receipt

The mode accepts existing `--supported-type`, `--plugin-inventory`,
`--vst3-moduleinfo`, and `--candidate` arguments. Missing evidence remains
unknown; these arguments do not trigger a plugin load. `--auto-select` requires
`--tone` and cannot combine with `--alternative`, `--recipe`, or runtime host
arguments. It selects but never executes the chosen recipe.

The JSON receipt has `scope: declared-compatibility-selection`, exact pak
identity, local tone ID, ordered `assessments`, and manual exact references under
`manualAlternatives`. Each assessment records its role, recipe name/reference,
combined status, and separate type/dependency receipts. On success, `selection`
is `preferred` or `fallback`, `selected` is the exact reference, and status is
`met` (exit 0). Otherwise `selection` is `none`, `selected` is absent, and status
is `unknown` (exit 3) if any candidate remains unknown, or `unmet` (exit 1) if
all candidates are known unmet. No candidate is silently retried or substituted
outside the declared list.

Existing modes keep their meanings: `--resolve --tone T` and `--check-types
--tone T` inspect the preferred choice, even if fallbacks exist. Explicit manual
alternative selection and direct `--recipe` inspection remain unchanged. A
fallback can also be explicitly inspected or tried through direct `--recipe`;
`--alternative` continues to address only the tone's manual array. Nothing
rewrites the pak's preferred reference or any stored user binding.

## Focused fixture

[The example](https://github.com/4zeban/tonepak-reference/blob/main/examples/ordered-fallbacks.tonepak/tonepak.json) offers complete
fictional Amp A as preferred, Amp B then Amp C as ordered fallbacks, and the
existing dry-gain recipe as a manual-only alternative. Their types/class IDs
and [metadata inventories](https://github.com/4zeban/tonepak-reference/blob/main/examples/ordered-fallback-inventories/README.md)
are explicitly synthetic. No native processing or amp sound is implemented by
these fixtures.

From the repository root with the documented Python dependencies:

[Run the reference commands](https://github.com/4zeban/tonepak-reference/blob/main/docs/commands.md#ordered-fallbacks).

| Supplied inventory, with explicit stage support | Result |
| --- | --- |
| All A/B/C exact and verified | Preferred A wins; later candidates unassessed. |
| A unverified; B and C exact/verified | A unknown, select B in curator order. |
| A and B incompatible versions; C exact/verified | Skip A/B, select C. |
| A incompatible; B unverified; C exact/verified | Skip unknown B, select C. |
| All incompatible | No selection, unmet; never select manual dry gain. |
| No plugin metadata, or no type support inventory | No selection, unknown; partial evidence is insufficient. |

The focused checks exercise both layouts, listing/catalog categorization,
preferred precedence, curator-order changes without recipe changes, unverified
and abstract candidates, no eligible offers, exact reference/duplicate errors,
manual exclusion, and preserved explicit selection. Older packages without new
fields retain their exact logical fingerprints and default behavior.
