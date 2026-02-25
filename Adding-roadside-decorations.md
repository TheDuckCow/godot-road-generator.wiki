In pretty much all games, you rarely have "naked" roads. You typically want to add content that is instanced on the side of the road, even directly on top of or over the road in some cases. The Road Generator thankfully provides options to meet these needs, without forcing you to use special classes or pre-authored content.

# Enable Decorations

<img width="800" height="304" alt="Godot screenshot showing how to enable edge curves" src="https://github.com/user-attachments/assets/5db464b7-129e-4981-ba28-913afd7f93b2" />

The first step is to enable "edge curves" on a RoadContainer. These are off by default to save on performance for people who don't need it, similar to AI RoadLane paths.

1. Select a RoadContainer you want to add decorations to
2. Tick the box
3. Notice the decoration curves added as children to each individual RoadPoint within that RoadContainer:
   - `edge_R`: The curve that runs along the edge of the "reverse" side of the RoadPoint, aligned with the far edge of the gutter but at the height of the road itself
   - `edge_F`: The curve that runs along the edge of the "forward" side of the RoadPoint, aligned with the far edge of the gutter but at the height of the road itself
   - `edge_C`: The curve that runs along the center of the road. If you have an even number of lanes on either side of the center line or you are using the "Divider" alignment mode (RoadPoint -> Road Generation -> alignment), then this center curve will exactly follow the center line of the road. In geometric alignment mode, this is simply the geometric center and may not align with any specific lane, especially with changing lane counts

# Add decorations

The sky is the limit here once you've enabled curves. Any method of procedural placement will work, but here are a few options

## CSG nodes

This is a great option for adding sidewalks, continuous barricades, as well as (optionally invisible) walls.

1. Add a `CSGPolygon3D` node as a child of one of the edge curves
2. Change it to Path follow mode
3. Then pick the reference path to be the parent - be careful to pick the actual parent and not one of the adjacent curves
4. Set the mode to "local"
5. Then adjust the shape of the polygon, likely dipping the lowest y values to be the same or more than the -y gutter values found on RoadPoints so they aren't floating. This is how one example looks used in the Museum scene:
    - <img width="189" height="192" alt="CSG Polygon 3D Polygon shape " src="https://github.com/user-attachments/assets/38d9813e-b2c7-4590-894a-7a572255ef8a" />

6. Adjust other settings as desired, such as defining the material.
7. Decide whether to enable collisions or not - it's a setting on the CSG node itself, which will then be created at runtime

In the end, you may end up with a configuration looking like this:

<img width="386" height="492" alt="CSG node settings" src="https://github.com/user-attachments/assets/81030747-0707-4d98-8605-2b04c1a0079e" />

The nice thing is once you set this up, it's actually a generic resource since the path to the parent curve is relative (even though in the Ui it *looks* like it's hard coded to reference the name of the parent node). You could save this branch as its own scene, and then instance onto all other RoadPoint curves to have one shared resource.

## Instances along curve and custom placements

Though not implemented by the plugin at this time, it's pretty easy to create your own scripts for adding instances of meshes or using a multimesh instance along a curve. Take a look at the documentation for [Curve3D class](https://docs.godotengine.org/en/stable/classes/class_curve3d.html), just be mindful that you keep track of global vs local transforms

Note: the https://github.com/TheDuckCow/godot-road-generator/issues/278#issuecomment-3454130428 feature work will be providing some out of the box solutions in v0.10.+

# Gotchas

- If you delete a RoadPoint or disable decoration curves, your added decorations will be lost
- If you plan to add a center divider lane decoration, such as a barrier between traffic going opposite ways, bear in mind the "alignment" option you have on RoadPoints
  - <img width="660" height="508" alt="alignment-decoration-impact" src="https://github.com/user-attachments/assets/a295181e-f90c-4bc7-b775-f29a3ebf5116" />
- Decoration curves are currently just an approximation of the edges of roads, and may not follow exactly if there is harsh kinking or overlapping prior/next_mag values on adjacent RoadPoints. Less those curves as needed
  - Note: the https://github.com/TheDuckCow/godot-road-generator/issues/278#issuecomment-3454130428 feature work will be improving this

