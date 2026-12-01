# Tonepak plug-in compatibility plan

The [pre-download matcher and stock edition view](../plugin-compatibility.md)
define shared requirements and evidence. A catalog can explain what a tone
needs before download, and a host can match it against the locally authorized
plug-ins. The recipe carries portable identities and requirements. The host
supplies installed build facts and authorization evidence without publishing
paths or account data.

Use-time authorization is distinct from [redistribution terms](../catalog-metadata.md).
Start with [VST3 class dependencies](../vst3-dependencies.md) and
[ordered fallbacks](../ordered-fallbacks.md).

## Acceptance cases

| Case | What to verify |
| --- | --- |
| Identity and version | A renamed or relocated plug-in still matches. A similarly named class with a different ID does not. An untested version remains unknown unless the recipe and evidence allow it. |
| Edition and feature evidence | Known missing features are unmet, individually enabled features can satisfy a recipe, and incomplete or stale evidence stays unknown. |
| Temporary authorization | After a trial or entitlement expires, a prior receipt does not establish current authorization. An eligible fallback may be offered. |
| Native processing | Report identity discovery, state restore, feature availability, and bounded audio processing separately. A short render does not prove the absence of licensed or external dependencies. |
| Assets | With a controlled external asset, compare the exact, moved, missing, and mismatched cases without treating a path or filename as identity. |

Fixture evidence should bind the exact build, class, state and processing
profile. Record what was actually observed rather than claiming support for
an entire product or class of installations.

## Responsibilities

1. **Authoring.** Derive requirements from the effective recipe when those
   requirements can be verified. Represent partial knowledge as partial.
2. **Catalog.** Bind the compatibility summary to the exact pak and recipe
   fingerprints. Show met, unmet and unknown with the reasons available.
3. **Host.** Match a trusted inventory and prepare selected stages using
   current authorization. Keep private paths and vendor-specific discovery
   outside the common format. Reuse unchanged processing evidence only while
   its build, state and processing profile still match. Check authorization
   freshness independently.
4. **Fallback.** Honor curator order and report which requirement ruled out a
   preferred recipe. Do not silently interpret opaque state as authorization.
