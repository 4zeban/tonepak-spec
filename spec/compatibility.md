# What a compatibility result means

Tonepak distinguishes four kinds of information:

| Information | Owner and meaning |
| --- | --- |
| [Discovery labels](catalog-metadata.md#recipe-owned-fields) | The author says what a recipe was designed for. The labels can inform filters, search order, or explanations. They MUST NOT establish compatibility, rule out an otherwise matching candidate, or authorize loading. |
| Authored requirements | The effective recipe declares types, dependencies, processing constraints, and known gear. These are independent of labels. |
| [Evidence](plugin-compatibility.md) | A catalog or tester can describe an exact edition. A host can compare against a current, scoped inventory. A result means only what its checks established. |
| Local decisions | The host owns discovery, trust, preparation, audition, and which route to activate. Local paths, inventory, and user exceptions do not travel with the recipe. |

## Authored gear

A stage with exactly one bound plug-in dependency MAY declare
`gearRequirements`. Identifiers are case-sensitive and scoped to the bound
plug-in class. They can identify internal models or other separately available
features, not substitute plug-ins. Use identifiers the exporter and potential
consumers can share; human-facing edition labels do not identify gear.
A reader that does not know how to observe an identifier can still report
the requirement.

```json
{"coverage": "partial", "required": ["amp:british-100"]}
```

Omission means unknown. `partial` means every listed item is required,
but there might be others. `complete` asserts that the list is exhaustive
for that stage's authored configuration; only an explicit empty complete
list asserts no additional required gear. Up to 128 distinct IDs of 1–128
ASCII letters, digits, periods, underscores, colons, or hyphens are allowed;
each starts with a letter or digit. A stage may also refer to other assets,
but cannot use this declaration with zero or multiple plug-in bindings.
Known statements do not prove that the local copy has that gear unlocked.

This is logical recipe content, in both storage layouts. Active stages
contribute to compatibility; bypassed stages retain declarations without
contributing active requirements. Unchanged and moved stages retain their
declarations. Added and replaced stages use only their own declarations.
Removing a stage removes its requirement from the resulting chain. A
`set-vst3-parameter` edit MAY supply a replacement `gearRequirements`
declaration for the resulting configuration, including a reaffirmation of
the former list. Without it, that edit clears the previous declaration
because the native control may select different gear. These rules apply
after each edit in order; an inherited base is never rewritten.

Existing editions without these fields retain their fingerprints.
Older strict readers may reject editions that use the new fields.

## Inventory match, preparation, and local exceptions

- **Pak integrity** means the authored data, fingerprints, references and
  reconstruction validated. It is not approval to run code.
- **Declared match** means the checks performed against the supplied
  inventory found the relevant requirements met. State which checks were
  performed. A known mismatch is distinct from an unknown check or an
  omitted check. Inventory match does not establish state recall, audio
  behavior, or unobserved gear or permissions.
- **Prepared** means the host actually prepared the selected chain for a
  specified local build and processing context. This is separate from the
  declared match and does not change it. A successful probe is not proof
  that an opaque preset used the intended model or produced the intended sound.
- **Local override** is an optional, explicit host/user decision to audition
  a trusted, same-class build which does not match an authored version
  policy. It is not a declared match, does not rewrite the pak, and does not
  override integrity, trust, independent exact-build requirements, or
  preparation checks. A host that remembers a user's acceptance should bind
  it to the exact recipe revision and fingerprint, affected stage, and
  verified local build. A replacement build reporting the same version
  needs a fresh decision; a saved choice is not proof of current readiness.

A host need not implement a particular scan, probe, storage format, UI, or
level of checking. It must not report a check it did not perform or label a
substitution as faithful playback of the preferred recipe. Once preparation
fails, a host can independently assess and prepare a curator-listed
[fallback](ordered-fallbacks.md). A [manual alternative](manual-alternatives.md)
is never an automatic candidate. Keep a working route if safe, or report that
no route is ready. A local override is not part of curator fallback order.
