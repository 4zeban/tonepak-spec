# Proposal — a manifest and separate recipe files

**Status:** implemented as the provisional [split manifest layout](../manifest-layout.md). This document retains the design rationale and original proposal; the linked layout specification defines current requirements. The original single-file layout remains valid.

## Why split the files?

A curator editing the tone picker works on the collection. A toner changing an amp setting works on a recipe. A small YAML manifest and one JSON document per recipe revision would let them review those edits independently. A curator could also copy a recipe file and its bases into another pak without extracting objects from a large JSON array. The cost is a more capable reader: it must safely parse two data formats, resolve paths, and detect incomplete copies.

The manifest is the index. Only listed recipe files participate in the collection. The simplest outline pak would have two files: a manifest with an empty tone list, and a single outline recipe.

## Night Signal in the proposed layout

```text
night-signal.tonepak/
├── manifest.yaml
└── recipes/
    ├── album-level.json
    └── chorus-level.json
```

Below is a proposed manifest for the [existing Night Signal example](https://github.com/4zeban/tonepak-reference/blob/main/examples/night-signal.tonepak/tonepak.json). The fingerprint values and tone choices come from that example.

```yaml
layout: tonepak-manifest-draft-1
id: urn:example:pak:night-signal
revision: first-edition
name: Night Signal — gain exchange
curators:
  - name: Sam
recipes:
  - recipes/album-level.json
  - recipes/chorus-level.json
tones:
  - id: verse-rhythm
    name: Verse Rhythm
    preferred:
      id: urn:example:recipe:album-level
      revision: first-edition
      fingerprint: sha256:d2f050d0b5031bd1a2cd814bee8e3fac01fec657abf91e9b0b0b0399ae701f14
    aliases: [rhythm]
  - id: chorus-lift
    name: Chorus Lift
    preferred:
      id: urn:example:recipe:chorus-level
      revision: first-edition
      fingerprint: sha256:45d164129f680d2394f96f9b6e21897665ca09bf294ca6b5f4e7e76d8e1d0d4d
    aliases: [heavy]
    recommendation: Use Chorus Lift when the full band comes in.
fingerprint: sha256:92cf53d8cfc3876c4c504f19f1feb4dcfe83a4d4f45e4c980c75c9cecf2cd871
```

Each side file contains exactly the corresponding recipe object from the current example. Jules's file owns the stage, its −6 dB setting, the credit, and the recipe revision. Mira's file owns her credit, an exact base reference, and the edit to −3 dB. Her base reference is still a recipe ID, revision, and fingerprint. It can resolve in a differently organized pak. There is one authoritative copy of each recipe's contents.

## Reading and verifying

1. Identify the layout by the root entry point and its layout identifier. Reject a directory containing both recognized entry points when opening it as a single pak.
2. Read the ordered recipe paths from the manifest and resolve them relative to the pak root. Reject missing files, duplicate paths, ambiguous path spellings, symlinks, absolute paths, and traversal. Require resource bounds across all files as well as per file. For the YAML index, use a bounded, JSON-compatible data model with unique string keys and explicit field types. Exclude custom tags, aliases, and merges. IDs and revision labels are strings, including when a numeric-looking value needs quoting.
3. Parse each recipe using the current JSON rules and verify its fingerprint. Index recipes by ID and revision, reject conflicting identities, and resolve tone and base references against the included set. A recipe's validity cannot depend on what its file was named.
4. For the **existing resource-free draft-1 subset**, project back to its logical document before hashing: omit the storage-only `layout`, use the original `format` value `tonepak-directory-draft-1`, and replace the ordered list of paths with the ordered recipe objects. Retain all other pak fields. Apply the existing canonicalization and fingerprint rules. This explicit compatibility projection preserves the numbers above. A future model with new logical fields will need its own specified fingerprint inputs.

Moving or renaming a side file and updating its pointer preserves identity. Editing Mira's gain changes her revision and fingerprint and requires Sam to update the exact tone reference and pak edition. Jules's base revision and fingerprint are unaffected.

## Adoption questions

- **Scope of the first step.** Start with directories and the existing outline/gain subset. Decide separately when to specify ZIP intake and bundled assets. When assets arrive, the recipe should identify authored bytes and dependencies, and the pak should map them to storage or lookup information.
- **Reader compatibility.** Keep the current example and validator usable during evaluation. If adopted, factor both entry points into the same logical validation step. Unknown layout identifiers should produce a clear unsupported result.
- **Criteria for adoption.** Demonstrate both layouts yielding the same logical recipes, chain, credits, tones, and fingerprints. Exercise a file rename, a changed recipe, a missing base, and an unsafe path. Compare the effort to hand-edit and recurate the split example with the single-file version before designating either layout for wider exchange.
