# Tonepak v0 — technical draft

**Status.** Agreed design as of 2026-11-12. This draft describes the format's meaning and the responsibilities of its authors and consumers. The [discussion draft](../docs/tonepak-v0-overview.md) introduces the goals. This document is the reference for technical review. Examples describe behavior in prose. The [provisional directory profile](directory-profile.md) explores a small serialization and schema subset. It does not settle the full encoding or implement all semantics below.

A **tonepak** lets people publish sounds for others to play, adapt, and collect. A recipe can describe processing for any instrument or the human voice. A singer can load a song’s vocal effects, a guitarist can load its amp and cabinet sound, and a curator can offer both in one pak. Each activity works independently. The spec publisher defines a common format that any tool can read or write. No vendor, chart format, plugin family, authoring application, audio engine, or catalog has a privileged role.

## Navigation

- [What a pak contains](#what-a-pak-contains)
- [What the toner authors](#what-the-toner-authors)
- [Resources and compatibility](#resources-and-compatibility)
- [Finding and selecting a tone](#finding-and-selecting-a-tone)
- [Identity and publication](#identity-and-publication)
- [Credit, discovery, and redistribution](#credit-discovery-and-redistribution)
- [Worked example: Night Signal](#worked-example--night-signal)
- [Technical review questions](#questions-for-technical-review)
- [Draft boundary](#draft-boundary-and-earlier-work)

For implementable wire fields and validation rules, use the separate
[current directory profile](directory-profile.md). This design reference
continues to describe the larger intended format.

## What a pak contains

| Term | Meaning |
| --- | --- |
| **Recipe** | A reusable, authored description of a sound as an ordered chain of stages. It has an identity independent of the pak that carries it. |
| **Adaptation** | A recipe with its own identity that names one exact base recipe revision and records the toner's edits. An adaptation can serve as a base. |
| **Tone** | A named sound offered by the curator. Its entry in the pak points to a preferred recipe and can offer alternative recipes for the same sound. Its identity is local to that pak. |
| **Stage** | A step in a recipe. Its stable stage ID identifies the step for editing. Its implementation type specifies the playback instructions. |
| **Toner** | A person or group who authors a recipe or adaptation. |
| **Curator** | A person or group who selects, organizes, and recommends recipes in a pak. A toner may also curate. |

A pak contains **at least one recipe and zero or more tone entries**. An outline alone is a valid starting point for collaboration. *Included* means the pak carries the exact recipe revision, its authored files, and the same material for its entire chain of bases, with their credits. A pointer to someone else's collection cannot fulfill that promise. Several adaptations can share one included copy of a base.

*Offered* means a tone entry presents the recipe to the player. The ordinary picker lists the curator's tones. An included base remains available for inspection, reuse, and direct selection by a host even if it has no tone entry. A directory and a zipped `.tonepak` are two representations of the same collection.

## What the toner authors

An **outline** describes choices made so far, such as “distortion → amp → cabinet → EQ.” A **complete** recipe supplies a reproducible starting sound for every stage after inheritance. These descriptions concern authorship. **Playable** depends on a particular player's capabilities and local resources. A complete recipe may need an IR the player lacks.

Stages run in authored order with explicit sound-affecting choices, including gain, bypass, channel conversion, and routing where applicable. Each stage may have multiple descriptive **roles**, such as *amp* and *cabinet* for one suite preset. Suggested terms help discovery. Toners can add their own. Playback follows the implementation type even if the host has never seen a role tag.

An **implementation type** tells a player how to perform an operation. The recipe supplies its inputs, state, and settings. “Apply gain” and “load a plugin and restore its saved preset” illustrate shared operations. In the latter case the particular plugin is a dependency. One chain may combine implementations from several publishers. A procedure peculiar to one product can have its own extension type.

An explicitly chosen, reproducible factory default, an included preset, or fully specified settings can establish the starting sound. When both state and explicit parameter overrides are authored, restore the state first, then apply the overrides. An override identifies the parameter unambiguously for that implementation. A plugin's last-used session state cannot fill gaps in a complete recipe. A toner can replace an opaque preset even when it exposes no individual parameters to edit.

For a song’s *Lead Vocal*, a toner might sketch a de-esser followed by a compressor and a slapback delay. This is an outline until the processors and their settings are specified. A complete version would identify those implementations and reproduce choices such as the compressor threshold, delay time, and wet/dry mix. The current directory profile can already exchange the [vocal outline](https://github.com/4zeban/tonepak-reference/blob/main/examples/lead-vocal.tonepak/tonepak.json).

### Editing an exact base

An adaptation pins one direct base by recipe ID, revision, and content fingerprint. Its stored musical content is the toner's edits. To display or play it, apply the edits to the base's resulting chain. Every base must be present and verifiable, and ancestry must terminate. A missing base, cycle, or edit that cannot identify its target prevents reconstruction.

An edit can change a parameter, add, remove, move, or replace a stage. A renamed or moved stage keeps its stage ID. Replacing the amp **in** a stage keeps that stage ID and supplies the replacement amp's own settings. Adding another amp stage creates a new ID. This lets a toner address the EQ after the cabinet even when another instance of the same EQ appears before the amp. A personal tweak can be an unpublished adaptation.

Assess playback requirements on the **resulting chain**. If an adaptation replaces the only stage using a particular amp, playing the adaptation requires the new amp. Inspecting and applying those edits does not require installing the old one. The pak still includes the exact base so its authorship and contents can be recovered.

## Resources and compatibility

A **dependency** is a specific resource the sound uses, such as a plugin, amp model, licensed piece of gear, or IR. A **capability** is something the player must be able to do, such as restore preset state or process the specified channel layout. A complete recipe requires everything that affects its authored sound. An acceptable substitution belongs in an alternative recipe.

| Responsibility | What it supplies |
| --- | --- |
| **Recipe** | Identifies its dependencies and capabilities, including resources used inside opaque state. Identifies each authored file by a recipe-local key and exact content fingerprint. A toner-created preset that holds the toner's choices travels with the recipe. |
| **Pak** | Accounts for every included recipe's resources. It maps local keys to stored authored files and identifies how each dependency can be satisfied by bundled data or a matching local resource. A curator may supply a **source link** as an acquisition hint. |
| **Host** | Determines which resources and capabilities it has, how to obtain missing resources, and whether their identities match. A source link or filename alone cannot establish identity. |

All the information needed to copy a recipe, preserve its files, and inspect its declared requirements must be readable through the common format, including for unfamiliar implementation types. Two recipes can both use the local key *amp-preset* for different bytes. Identical bytes can be stored once. An asset may be distributed subject to its terms. Source links and lookup hints confer no authority to access arbitrary files or run pak contents. Hosts must bound resource use and keep pak paths within the collection when reading a folder or archive. A pak may carry [redistributable VST3 executables](bundled-vst3.md) with exact platform and class/version declarations and their license notices. Loading a bundled executable requires explicit authorization by the host and its user.

Declare the specific gear or content required when known. Record [authored gear requirements](compatibility.md#authored-gear) on the stage. An edition or bundle label belongs in recipe discovery metadata, not in compatibility checks. Merely authoring with a larger edition does not make it a requirement.

Use the exact authored plugin version and only explicitly accepted compatible versions or builds. Two platform builds can satisfy the same recipe if both are accepted and use the same authored settings or preset. Recreating the preset or changing parameters for another platform produces an adaptation. Host capabilities may vary by platform, plugin format, and installation. Seeing a plugin installed may leave the availability of its internal gear **unknown**.

### Standards, extensions, and faithful playback

The spec publishes versioned **standard types** for shared operations. New standard types can be proposed through public pull requests. Independent publishers can define **extension types** under unique names with clear public playback definitions. Both kinds follow the same rules for visible resources, requirements, and versioning. A published type version keeps its playback meaning. A change capable of affecting playback requires a new type version.

Tools can read, write, or play Tonepaks. A curator's tool can copy an implementation it does not understand if it preserves its instructions, declarations, and files. Players declare the exact type versions they support. V0 imposes no mandatory playback set. An unsupported type prevents playing the affected recipe and leaves other independent recipes available.

Faithful playback applies the authored chain, starting state, and settings under the declared processing conditions. For example, “tested at 48 kHz” is an observation. A requirement to run an amp stage at 48 kHz must be satisfied at that stage. Bit-for-bit matching applies only if a type explicitly promises it. A player must report a requirement it cannot satisfy rather than silently drop a stage or change its sound.

A toner may give **input guidance** such as “close-miked lead vocal” or “bridge pickup at full volume.” Hosts can use that guidance for discovery. The format requires no instrument classification. An authored high-pass filter on the vocal or gain reduction before the amp belongs in the chain. Device trim, local input processing, and expression-pedal bindings belong to the host. V0 describes the starting sound, including effects that respond to playing dynamics. Portable performance controls are deferred. When a player changes tones, the host determines transition timing, crossfades, and whether effect tails continue.

## Finding and selecting a tone

A chart **cue** selects a name defined by its charter at a particular point. A tone entry may supply **aliases** as discovery hints. A **binding** is the host's association between a chart name and a package-local tone. The host chooses its matching policy and where to remember the choice. A saved binding takes precedence over a new alias suggestion. Different charts can use different names for the same tone or use the same name for different tones. The pak needs no chart IDs or cue times. A matching media filename can suggest a companion pak.

**Alternatives** are recipes offered for the same tone. **Adapted from** describes recipe ancestry, independently of how a curator offers it. A **fallback** is an alternative the curator explicitly recommends for automatic substitution. The curator orders any recommended fallbacks on the tone entry. Two collections can therefore recommend different choices. Other alternatives are for manual selection.

A host can compare declared requirements with its local inventory and distinguish **met**, **unmet**, and **unknown**. It may use the curator’s order among known compatible choices and go straight to a listed fallback, even when the preferred recipe's compatibility is unknown. The player can still try the preferred recipe. See [ordered fallbacks](ordered-fallbacks.md) for the inventory selector and [compatibility outcomes](compatibility.md) for preparation and local exceptions. Without an explicit fallback recommendation, a host may suggest a compatible alternative for the player to choose.

## Identity and publication

| Identity | What it follows |
| --- | --- |
| **Format version** | The rules a reader uses to interpret the document. |
| **Pak ID and revision** | The ID follows a continuing collection. Changing its selections, recommendations, or other curation information creates a new revision. Starting a separately curated collection creates a new ID. |
| **Tone ID** | Stable within its pak. Renaming a tone or changing its preferred recipe preserves the ID. Splitting one choice into two requires at least one new ID. |
| **Recipe ID and revision** | The ID travels with the recipe across paks. An update continuing that recipe gets a new revision. An adaptation has its own ID and points back to an exact base revision. |

Published pak and recipe revisions are immutable. A human-readable revision label names the edition. A **content fingerprint** verifies its exact logical content. Two copies claiming the same ID and revision with different fingerprints present a conflict. A host can follow a pak ID and local tone ID for the curator's current choice, or pin an exact recipe revision and fingerprint independently of its collection.

Repacking a ZIP, using a directory, or moving a preset and updating its storage mapping preserves logical revisions and fingerprints. Changing the preset bytes changes recipe content. Changing a curator's source link while retaining the same required resource is a pak curation change. An archive-byte checksum alone cannot identify a logical edition. The precise fingerprint inputs, canonical representation, and on-disk identifier conventions remain to be specified.

## Credit, discovery, and redistribution

A known contributor has a display name and may supply a stable contributor ID. Recipes can credit multiple toners. Unknown authorship is valid. An adaptation credits its toner and retains the credits of its exact bases. The pak credits its curator or curators separately. Copying a recipe preserves its authorship.

**Subject** describes associations such as artist, album, song, or section. **Scope** describes intended reuse. Suggested scope tags such as *artist*, *album*, *song*, and *section* are optional and extensible. A recipe associated with track three can be intended for a whole album. A curator can recommend it for the chorus on track three without revising the recipe.

Authored credits, guidance, and curator recommendations travel with the collection. Community ratings, download counts, and listener reports stay in the catalog that collected them and can identify the recipe or pak revision they concern. Catalogs can index requirements independently of ratings and distinguish an included base from an offered choice.

An optional license declaration travels with the recipe revision. A standard license identifier or supplied terms may describe redistribution. Bases, adaptations, and bundled assets can have distinct terms. A collection's own terms do not determine the terms of everything it carries. A missing declaration is valid and means *redistribution terms unspecified*. Credit alone establishes no permission to redistribute. The open specification, its publisher, independent tools, catalogs, and the content distributed by their users are separate concerns.

## Worked example — Night Signal

*Night Signal* is a fictional song. The following describes what each person authors and what their tools can record for them.

1. **The charter names the sounds.** The chart calls for *rhythm* at 0:00, *heavy* at 0:42, and *rhythm* again at 1:08. Those names and cue times are enough to finish the chart.
2. **Jules authors the base.** For *Album Rhythm* revision 1, Jules selects an amp preset as reproducible starting state, sets the amp's drive to 4.0 as an explicit override, and chooses a cabinet IR that follows it. Jules takes toner credit and gives the recipe album scope. The authoring tool can assign stage IDs, identify the plugin and IR, and fingerprint the authored preset.
3. **Mira authors the difference.** Mira plays the chorus, keeps the cabinet, and changes the drive on the inherited amp stage to 6.0. Mira names the adaptation *Chorus Drive*. Its first revision records Mira's credit, the exact revision and fingerprint of *Album Rhythm*, and that single parameter edit. Loading it restores the amp preset, applies the resulting drive value of 6.0, and runs the cabinet IR.
4. **Sam curates the choices.** Sam includes both exact recipes, the authored preset, and the IR's resource information in *Night Signal.tonepak*. Sam offers *Verse Rhythm* with Jules's recipe and the alias *rhythm*, and *Chorus Crunch* with Mira's recipe and the alias *heavy*. Sam adds “Use Chorus Crunch when the full band comes in.” Jules's recipe serves as both the verse choice and Mira's base. The collection carries it once.
5. **A guitarist opens the MP3.** A play-along host suggests the companion pak by filename. The guitarist chooses *Verse Rhythm*, starts the recording, and switches to *Chorus Crunch* when the band comes in.
6. **A chart host opens the same pak.** It suggests bindings from *rhythm* to *Verse Rhythm* and from *heavy* to *Chorus Crunch*. Once chosen, they let the host switch at 0:42 and switch back at 1:08. Another chart using *A* and *B* can bind to the same tone IDs. Neither chart requires edits to the pak.

If Sam later prefers another chorus recipe, a new pak revision can keep the *Chorus Crunch* tone ID. A guitarist following that tone gets Sam's new choice. A guitarist who pinned Mira's revision retains the sound they selected.

## Worked example — a mixed-plugin recipe

Consider a separate recipe with three stages. The pedal and amp are plugins from different vendors. Both support the same illustrative, versioned operation for initializing a plugin and applying authored parameters. The operation names here describe behavior. Concrete standard type identifiers and versions are still to be defined.

| Stage in signal order | What the recipe declares | What the host must reproduce |
| --- | --- | --- |
| 1. Distortion pedal | The pedal's plugin identity and accepted builds, a reproducible factory default, then two explicit overrides for drive and output level. | Initialize that specific pedal to the chosen default before setting the identified parameters in their declared domains. Prior session settings would give a different starting sound. |
| 2. Amp suite | A different plugin identity and accepted builds, an included preset fingerprint, and the specific amp model the preset selects. The toner saved the preset with its internal cabinet disabled. | Restore the verified preset on the accepted amp plugin. The preset supplies the amp and cabinet-switch settings. The declared model makes the content requirement visible even to a reader that cannot decode the preset. |
| 3. Cabinet IR | The identity of the required impulse response, the IR implementation type and version, the channel treatment, and the authored gain and normalization behavior. | Apply the intended cabinet response once, after the amp, with the declared channel and level behavior. A different file with the same name is insufficient. |

A host with the declared type versions, accepted plugin builds, verified amp model, and matching IR can resolve these requirements. If the amp plugin is installed but cannot report whether that model is available, model availability is **unknown**. If the required IR is known to be missing, that requirement is **unmet**. The curator can still copy the preset, dependency declarations, and entire recipe in either case.

If this amp instead requires a proprietary command to select a scene *after* restoring state, a type definition must specify that procedure and its ordering. A host can use a standard type if its defined semantics already express the action. Otherwise the recipe needs a versioned extension type that does. Inferring the command from the vendor name, or omitting it on a host without support, would leave the starting sound unspecified.

## Questions for technical review

Use the examples to identify concrete ambiguities. For each one, name the stage or resource, describe two plausible interpretations, and say what a musician, curator, or catalog would observe. Distinguish an open encoding choice from a missing playback rule.

- **Plugin identity and state.** What information would two hosts need to identify the same accepted build, establish the specified default, and apply a parameter or restore a preset unambiguously? Which details belong in the plugin type definition?
- **IR processing.** Could two hosts agree on the IR bytes but differ in channel mapping, gain, or normalization? Which decisions must be fixed by the type version and which must the toner supply?
- **Compatibility reporting.** Can the common declarations distinguish a missing plugin, an unknown internal model entitlement, and an unsupported type without inspecting proprietary preset bytes?
- **Reuse and verification.** Can a curator copy an unfamiliar stage and all its authored data, and can another reader verify the exact base revision after repackaging? The format still needs concrete edit encodings and rules for computing logical fingerprints.

## Draft boundary and earlier work

The open format is to be distinguishable from the earlier experimental format. Existing material can be migrated or recreated from its sources. Open-format readers have no obligation to import prototype paks. The earlier provider-family draft, illustrative manifest reference, and CLI plan belong to the historical prototype. They are not distributed as part of this standalone specification and are not an implementation source for it. This specification describes the open design.

The full format still needs serialization and fingerprint rules, resource and edit encodings, concrete standard type definitions, and a distinguishable format identifier. This semantic draft does not assign those values or claim conformance for an existing player. The separate [directory profile experiment](directory-profile.md) proposes values for a bounded subset only.
