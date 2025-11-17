Learn how to customize materials and road markings.

## Overview

The Road Generator by default provides a default simple material that is used whenever a new RoadContainer is added. The lane markings are based off of US roads / highways. You can override this with your own custom material to create your own effects, such as the more stylized one below:

<img width="701" alt="custom material support" src="https://github.com/user-attachments/assets/786b887e-b23e-4129-9568-474e4bdaae08">

This guide will walk through the high level steps on how to get an entirely custom material working.

## Trim sheet setup

As of writing (v0.5.1), the key way lanes are marked on the road is through special treatment of UV columns within the source texture. Any material slotted in will assume to have UV1 assigned according to this trim sheet layout, which looks like the below.

![road_texture_labeled](https://github.com/user-attachments/assets/dfa1e40c-1073-4a55-933c-257ba5e1d273)

The trim sheet is split in 8 equal width columns, with the following use cases (going left to right):

1. Shoulder: where the left-most side is the edge of the road, and the white line on the right is part is in bounds with a little extra margin
1. Slow lane: no markings on the left in bounds, only the dotted line on the right
1. Middle lane: where there is only a dotted right line on the right
1. Fast lane: where there's a single solid yellow on the right (the double yellow will occur as fast lanes on opposite directions each contribute their own single yellow line, plus a little margin)
1. Two-way: where it's just a single lane in both directions, and thus the lane must have a yellow strip (now on the left) - the white line is *not* in this texture
1. One-way: where there just needs to be a white line on the inside left
1. No marking: Intentionally has no markings, used for lane transitions or unsolvable connections
1. Unused: A currently unused slot, may be utilized in the future!

Potential future improvements:
- Collapse the Slow & fast lanes use cases together, or maybe reserved as a UV-"alt" to allow for more texture variation?
- Collapse the Fast and Two-lane use cases together, convert two-lane into a dotted yellow
- Use the right for most critical decals (crosswalks? Cross lines or corners?)

## Steps

1. Find the `addons/road-generator/resources/` folder, and locate either the `road_texture_template.afdesign` file (vector format, more formats to be provided in the future) or the `road_texture.png` image as a starting point
1. Open either of these files, and align your own custom textures on top of this trim sheet.
    - If you are creating a PBR material, you must unfortunately ensure that you do all operations in parallel in lining up each map into the right location
    - Each column needs to be vertically and horizontally seamless on its own. A "fast lane" texture's end may end up connecting to the start of a "no markings" lane due to a lane transition. Horizontal direction needs to be seamless so there aren't extra marks creating boundaries between the lanes.
1. Save this out to a file
1. Create a new material, or duplicate the provided one in resources into your own project work
    - You should probably avoid directly modifying the addon-provided material, lest you ever update the addon and lose your customized work!
1. Slot this texture into the albedo channel
    - If using a custom shader, just make sure this texture is used to drive lane markings based on the UV1 layouts created by the RoadSegments.
    - For PBR realism, consider layering an asphalt detail texture with the above road marking textures.

## Final result

In the case of the "inked" road example above, you might come up with a final texture like this one below - noting that in this case, since this was for use in a racetrack, the "double yellow lines" were intentionally not created. Compared to the original manual drawing that produced this texture, the main post-processing work was to (mostly) straighten out some lines and ensure the very top and bottoms of the lane lines were seamless and lined up.

![inkline_road_example](https://github.com/user-attachments/assets/c0f05657-4a9c-4ccb-9693-a0beb86fe42b)

*Want to see how this looks in an actual game? Check out [Makin' Paper](https://theduckcow.itch.io/makin-paper-r1) or [Racin' Paper](https://theduckcow.itch.io/racin-paper-r2) which both used the above penciled style.*