This page provides an overview of what to expect when migrating from v0.3.4 to v0.4.0 of the plugin.

# Migration steps

1. Download the latest version of the plugin from the [releases page](https://github.com/TheDuckCow/godot-road-generator/releases/).
1. Open the folder of your current Road Generator plugin in your project
1. Close Godot
1. Delete the current plugin folder entirely
1. Copy over the new folder you just downloaded, final path should be the same as before: `/addons/road-generator/`
1. Re-open Godot and open your project. *You will face some warnings of broken dependencies*
1. Click on "Fix dependencies" button. This will auto resolve all but one: RoadNetwork (which was renamed to RoadContainer)
1. Click on the folder icon to the right of each remaining broken link:
  - "road-generator/road_network.gd" -> "road-generator/nodes/road_container.gd"
  - "road-generator/lane_segment.gd -> "road-generator/nodes/road_lane.gd" (if you don't see this, no fret: you just haven't used AI lanes in your project so-far)
1. Re-enable the plugin from Project > Project Settings > Plugins: Road Generator


# Why is this update not backwards compatible?

In preparation for a better long-term user experience, we chose to make backwards breaking changes in this release to prepare for upcoming features. This includes preparation for intersection support (which is still coming soon) and generally better user interactivity with creating roads. We aim to not have further backwards compatibility breaking, but it is possible up until version 1.0.

# What are the breaking changes?

Some script names changed, as well as the structure of nodes placed in the scene.

In the old plugin (v0.3.4 and earlier), the following scene structure is constructed after adding a RoadNetwork node (the primary "root" Road node):

- RoadNetwork
  - Points (a spatial, no script)
    - RoadPointA (user added road_point.gd instance)
    - RoadPointB (user added road_point.gd instance)
  - Segments (a spatial, no script)
    - RoadSegment between A and B; invisible in the editor screen.
      - RoadLane

Then the user would then need to know to add RoadPoints as children of the Points node. The plugin would mechanically add the generated mesh geo under the Segments node. However, we needed to introduce the concept of geometry or details that belong to a Segment between to RoadPoints (such as railings, sidewalks, etc). We decided to pivot to below structure instead, so that every RoadSegment (invisible in editor) very explicitly "belongs" to one RoadPoint (visible in editor) and there's no confusion as to where new nodes should be placed:

- RoadManager (New node, now meant to be the parent of all "Roads")
  - RoadNetwork -> Renamed as RoadContainer
    - RoadPointA
      - RoadSegment (still hidden, but mesh bounding box visible when selecting RoadPointA)
      - RoadLane
    - RoadPointB

The newly renamed "RoadContainer" is intended to be analogous to one "road". That is, the length of roadway between two intersections. We call it a RoadContainer so that it can also 


# New icons

The old visible layout:

![image](https://github.com/TheDuckCow/godot-road-generator/assets/2958461/b4d065d9-f334-41ce-ad87-e1bb1b652556)


New icons and example hierarchy (as seen in editor, RoadSegments not visible)

![image](https://github.com/TheDuckCow/godot-road-generator/assets/2958461/9354770f-d1c0-41e5-9318-ca9acfe18297)
