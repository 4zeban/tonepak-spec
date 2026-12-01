# Tonepak v0 — discussion draft

**Tonepak proposes an open way to share the effects recipe for any instrument or voice.** A singer might want the de-esser, compression, and short echo heard on a song’s lead vocal. A guitarist might want the sound of its rhythm part. A tonepak can collect both recipes, travel alongside an MP3, be used with a chart or loaded and used to play on its own.

## Goals

- **Reproduce the authored sound across compatible players.** A recipe identifies its processing stages, their order and settings, and the plugins or assets they require. A player can explain what it can play, what is missing, and what it cannot verify.
- **Let people build on each other’s work and keep their credit.** A toner can share a rough outline, publish a complete recipe, or adapt another toner’s exact revision. A curator can collect those recipes and their bases in a new pak.
- **Keep chart authoring independent of tone design.** A charter chooses what to call a sound and where to use it. The player or editor connects those names to tones offered in a pak.
- **Give independent tools a common format.** Players, editors, and catalogs can use the parts they need. Recipes can mix gear from different vendors. Published extensions can describe playback operations beyond the shared standard types.

## One pak, many ways to play

For the fictional song *Night Signal*, Jules dials in an amp and cabinet and publishes the *Album Rhythm* recipe. Mira likes it for the chorus with one change: more amp drive. She publishes *Chorus Drive*, an adaptation that credits Jules and records the edit. Sam collects both and offers two tones in the picker, *Verse Rhythm* and *Chorus Crunch*.

A guitarist plays the songs MP3 in a compatible tonepak player; chooses between those tones by hand and plays along. 

A chart for the same song calls for *rhythm*, then *heavy*. Sam’s pak offers those words as aliases. A tonepak compatible chart player app can suggest matches and remember the guitarist’s choices and load the tones at the times specified in the chart.

The [technical draft](../spec/tonepak-v0.md) defines the agreed semantics, walks through a mixed-plugin chain, and identifies decisions still open for the full format. A separate [directory profile experiment](../spec/directory-profile.md) supplies a schema and working example for a deliberately small subset.
