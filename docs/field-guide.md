# Tonepak Field Guide

These examples show how Tonepak fits together. They describe fictional gear and
illustrative host choices, not requirements for an app's user interface. For
the rules, see the [format profile](../spec/directory-profile.md) and
[compatibility outcomes](../spec/compatibility.md).

To step through the failure cases, open [the interactive guide](field-guide/index.html)
from a local checkout. The diagrams and examples below can be read directly
in the repository without running scripts.

## 1. One format, many apps

![Independent authoring tools produce recipes. A curator groups them in Night Signal. A DAW, a live rig app, and a practice app can each open the same pak without depending on the original editor.](field-guide/ecosystem.png)

## 2. Adapt the sound and preserve the credit

![Mira and Noor make separate adaptations of Jules's exact base. Sam chooses how to offer the resulting recipes, without replacing their authorship.](field-guide/adaptation-and-credit.png)

## 3. Branch a recipe without changing the original

![Jules publishes a second revision. Mira's and Noor's existing adaptations still point to Jules's first revision. Their resulting chains can require different amps.](field-guide/recipe-branches.png)

## 4. Load an installed plug-in

![Validate the pak as data, match a trusted local installation, prepare the recipe, and activate it only when ready. An authored fallback is checked independently.](field-guide/installed-plug-ins.png)

Night Signal prefers Mira's **Chorus Drive** with Amp A. Sam lists Noor's
**Chorus Alt** with Amp B as an automatic fallback. A third, dry recipe is
manual only. Here are several things the host might encounter:

| What the host finds | What it can explain or do |
| --- | --- |
| The recipe says “Designed for Studio”; the user has Standard with the required model unlocked. | The label helps browsing. It neither vetoes a match nor proves one. If the requirements match and the preset prepares, play Chorus Drive. |
| The recipe names a model and the host knows it's locked. | Report the missing model even without a compatibility sidecar. A curator-listed fallback can be assessed independently. |
| The host can't verify whether the model is unlocked. | Say **unknown**, not **missing**. This example host uses a prepared fallback rather than silently substituting gear. |
| Class and version match, but the exact build can't be verified or has the wrong hash. | Report **can't verify this build** for missing evidence or **build doesn't match** for a verified mismatch. They are different outcomes. |
| The declared checks pass but the plug-in refuses the preset. | Report a preparation failure. An inventory match alone isn't proof of playback. |
| A trusted newer version is installed and the host permits a trial. | Let the user opt in and audition it. If accepted, that is a local exception for that exact build, not a change to the authored requirement. It doesn't bypass integrity, trust, or an exact-build pin. |

An invalid pak stops before loading anything. If no eligible recipe prepares,
the host can explain what happened and offer a manual choice. The dry recipe
is not an automatic substitute.
