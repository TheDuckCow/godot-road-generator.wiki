# AI Disclosure

The [No-AI policy](https://github.com/TheDuckCow/godot-road-generator/blob/dev/CODE_OF_CONDUCT.md) went into effect on Nov 21, 2026 to clarify no AI generative contributions would be accepted - meaning no AI assets, AI code, or AI written communication. At that time, no merged code from external contributors had disclosed use of AI in their pull requests explicitly. Likewise, no assets (textures, models, documentation, etc) were generated or modified by AI in any way.

However, to be sure, we the owners proactively reached out to all users who made non trivial contributions to see what, if any, AI was used without our knowledge. As a result of this effort, we became aware of some AI-assisted code that was merged in.

We will mark this addon as containing AI until these areas are removed or reworked.

**The goal is to rework these areas so we can restore the status of "no AI usage" in this repository.**

## Existing AI-affected areas

- Top-side geometry for procedural intersections

## Affected releases

This affects Road Generator releases 0.9.0 - 0.9.5, possibly 0.9.6 depending on when that release goes out.

## Rejected code contributions

At the time the policy was released, there were a few open pull requests that contained AI generated code. Despite them being desirable features, **we rejected those changes** in favor of doing that work without AI at a later time.

## Plan to rework these areas

To reframe this in a positive light, it puts pressure on implementing the plans described here:

- [Refactor RoadSegments](https://github.com/TheDuckCow/godot-road-generator/issues/479): Reworking road mesh generation to be more optimized, better control normals, and allow for more advanced shader options
  - RoadSegments are not one of the affected areas, but reworking these means also redoing the endcap and intersection geometry to match anyways
- [Decals and custom lane markings](https://github.com/TheDuckCow/godot-road-generator/issues/145) may become more feasible with the new geo construction, as we can make use of extra layers and data
- [Shrinkwrap road to terrain](https://github.com/TheDuckCow/godot-road-generator/issues/144): We can design for this use case in mind, even if not implemented right away.
- [Fix normal discontinuity at RoadPoints](https://github.com/TheDuckCow/godot-road-generator/issues/281): By reworking the code to calculate normals explicitly, we'll be able to fix this issue directly instead of implementing a workaround.

Other efforts this could enable and are being designed:
- Variable lane-widths, which could be used to support bike lanes, traffic lanes, etc
- Different materials per lane (either via shaders or actual material slots)
