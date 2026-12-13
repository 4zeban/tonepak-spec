# Tonepak

**Tonepak is an open format for sharing how a sound is made, without tying it
to the app that made it.** A guitarist can share a clean tone or a whole set of
sounds for a song. A singer can share a vocal chain. Someone else can open
the same package in a compatible tool, see what it needs, and make their own
version without changing the original.

## Why Tonepak exists

A good tone shouldn't disappear when a favorite tool stops being maintained.
Nor should a player have to ship a particular editor or know how a recipe was
created just to use it. Tonepak gives creators, curators, and app developers
a shared way to exchange tones while letting each do their own work.

- **Creators write recipes.** A recipe describes the processing chain,
  its settings, and what it needs. It can start as a sketch or describe a
  complete sound.
- **Curators offer tones.** A pak can give recipes useful names, group them
  for a song or a collection, and offer alternatives for different setups.
  The same recipe can appear in more than one pak without changing its identity.
- **Hosts decide what they can run.** A player or editor can inspect a pak,
  explain what's missing, and choose a supported recipe. It doesn't need the
  original creator's tools, and it doesn't have to support every kind of effect.

For example, someone might share a tone called **Chorus** with a preferred
recipe and an alternative that uses different gear. Another creator can adapt
the recipe while keeping a link to the original and its credit. A chart can
keep asking for **Chorus** without pointing to any particular pak: the player
owns that mapping.

Tonepak makes those choices explicit. It doesn't promise that every recipe
will sound the same everywhere, that every dependency can be redistributed,
or that a valid package can play on every setup.

## See how it fits together

![Tonepak lets independent authoring tools and apps exchange recipes without sharing an editor or audio engine.](docs/field-guide/ecosystem.png)

The [Tonepak Field Guide](docs/field-guide.md) shows how creators share and adapt
recipes, how credit survives a branch, and how a host handles an installed
plug-in that matches, fails to load, or needs a fallback.

Creators can also include [optional editable source files](spec/authoring-sources.md)
so others can adapt a tone in an authoring tool. Playback does not rely on those files.

## Using Tonepak in your project

Start with the part that fits your app. A catalog can show tones and their
requirements without processing audio. An authoring tool can export recipes
and revisions. A player can validate a package, check its own capabilities,
and tell the user why a recipe or fallback is available. If a package carries
native plug-ins, deciding whether to trust and run them is a separate host
decision, not part of opening or validating the package.

- [Read the design](spec/tonepak-v0.md) for what recipes, tones, and adaptations mean.
- [Read the current format](spec/directory-profile.md) and [schemas](schemas/) to implement a reader or writer.
- [Try the Tonepak reference tools and examples](https://github.com/4zeban/tonepak-reference) to check your implementation or get a feel for the format.

Links to the optional tools and examples require access to the
`4zeban/tonepak-reference` repository on GitHub. You can implement the
format using the public spec and schemas alone.

This is **Tonepak spec v0.5**, a draft. It covers a subset of the design, and
different readers may support different recipe types. Original contributions
are licensed under [GPL-3.0-only](LICENSE).
