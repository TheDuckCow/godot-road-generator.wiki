This page provides an overview of how to hand model custom road pieces to use in Godot.

# Context

While the easiest way to create roads is by using the procedurally generated segments this addon provides, sometimes you need to have more custom meshes or need more control. 

However, it is still nice to get all the other benefits the Road Generator provides, namely AI path following lanes and connection/snapping tools. This tutorial shows a way to get the best of both, and how to start with the procedurally generated geometry in order to save a little time.

For the purpose of this tutorial, we are assuming you have a section of road in your game you want to convert into a custom section. If you instead wanted to start with a pre-made custom step, you can skip to a further along step. In this case, let's use the case example of adding a bridge piece to your game. We will visualize creating a custom 2x2 intersection, but the concepts apply to any roadcontainer with 1 or more "open edges".

# Tutorial steps

1. Create your road network, with these best practices in mind (or start with step 3, if you just want to create an intersection)
    - Use a RoadManager root node, which contains children
    - Use RoadContainers to group logical sections together, typically one container = 1 stretch of road between two intersections.
    - When using containers, though it doesn't impact performance, it's worth trying to make the original of the RoadContainer be near the actual RoadPoints it contains (it's more annoying to move this later).
    - Once https://github.com/TheDuckCow/godot-road-generator/issues/147 is done, you can also nest multiple containers together to give more hierarchy and structure.
    - Use the connection tool (+ mode) to bridge the gap between two RoadContainers to ensure the entire network gets closed up.
1. Identify one RoadContainer to convert into hand-modeled
1. Right click that container, and save to a scene (or create a new scene with RoadContainer as the root)
    - Notice how the RoadPoints of this RoadContainer are now more grayed out and cannot be directly selected.
    - For all intents and purposes, the parent road manager now treats your saved subscene as a static block, like a puzzle piece.
    - You might want to change the root node name to something descriptive if you haven't already, but be aware that changing node names in your source scene may break the connections between other road elements.
    - For our 2x2 intersection, we start with a fresh scene which looks like this - we have overlapping geometry, but we'll fix that later
    - <img width="800" alt="src_scene" src="https://github.com/user-attachments/assets/60587dad-2a56-4c17-be36-1f9992306fbb" />

1. Open the new scene and save it out to a gLTF file. In godot 3.5, this is: Project > Tools > Export gLTF
    - Godot automatically will re-import this model after you export this, trying to treat it as a part of your project files. We suggest you export it into a new temp folder within your project, then manually move it outside your godot project after.
    - <img width="551" alt="export_gltf" src="https://github.com/user-attachments/assets/97848d1d-e162-4d87-9e75-4eda406cf356" />
    - **NOTE:** There is a bug in godot 4 to get the gLTF to export with the road geometry, read more here: https://github.com/TheDuckCow/godot-road-generator/issues/207
1. Now open this gLTF file in any 3D modeler, and edit away!
    - For the purpose of this tutorial, we'll showcase using Blender
    - Even if you completely throw away the original geometry provided by the Road Generator, you still can use it as a reference for the positions of the RoadPoints which are exported as empties. 
    - Some tips from my own experience, written with Blender operations in mind:
        - Clear all parents and apply position, followed by deleting all empties that came from the gltf file - we don't need to keep them, as we only really care about exporting a single mesh
        - Start by selecting all verts in edit mode across all meshes, and use the "merge by distance" operaetor to ensure all faces are connected
        - Then, use tris-to-quads to make the meshes easier to work with
        - Consider duplicating your original import meshes into an archive or separate collection, so it's easy to debug if you accidentally shifted the verts that should *not* be touched, ie those on the outside edges which form the profiles of the connections.
        - At this point, your scene could look like this:
        - <img width="500" alt="initial_model_editing" src="https://github.com/user-attachments/assets/e30a306b-91a4-4e23-8439-8cc70f6a8d91" />
    - After you finish your modeling, you should end up with a single mesh more like this. How to achieve this modeling outcome is beyond the scope of this tutorial.
    - <img width="631" alt="export_collection" src="https://github.com/user-attachments/assets/49fec40f-366b-4938-8ec2-deb5c567cfc5" />

1. Once ready, export the minimal part of your new mesh out to a new gLTF (suggested), this time into the godot project structure in a final persistent location.
    - If you are using Blender 4.2 or higher, it's a good idea to set up an "export collection" to make it very fast and easy to re-export the mesh in the future. There's a decent chance you realize you need to tweak something, and you don't want the hassle of figuring out settings each time
    - Suggested settings to change from the defaults for blender: 
    - <img width="233" alt="gltf_settings" src="https://github.com/user-attachments/assets/2c68c305-219b-44b7-9b59-90366bd73b38" />
1. Back in Godot, load up your saved RoadContainer scene. Select that root container node, and uncheck the box for "Create geo"
    - This is how we'll tell the addon to skip the mesh creation stage, while keeping all the other connection-related tooling.
1. Drag in your new gltf export, making sure the transforms are cleared out.
    - If you exported materials as placeholders as suggested, you'll need to go in and reconnect the original material that is currently referenced on your parent RoadContainer object
    - <img width="800" alt="import-and-override" src="https://github.com/user-attachments/assets/5c9cbea9-e99a-4df2-b5c1-6919f73840df" />
    - You probably also want to create a trimesh static body based on the imported geometry. The built in colliders are typically set up by the Road Generator, but this was disabled when we unticked "create geo" before. Be sure this gets saved into your editing scene, as it might get lost if you leave it as a child of the glb referenced child scene.
1. If you rely on the RoadLanes for AI path following, now is the time to create some extra lanes.
    - Thankfully you don't have to create *all* of the RoadLanes, just those not already auto generated by the original connected RoadPoints. If you haven't already, enable "Generate Ai Lanes" on the RoadContainer to save time creating these ones manually.
    - In the case of our 4way intersection, I decided to connect the inner most lanes as left turns, and the outter most lanes to right turns since that is most common. Once you set it up for one cardinal direction, you can use the transform dialog to create the other four orientations, result in 8 total custom placed RoadLanes (but sharing the same 2 curves between them all). If you turn off "Display RoadLanes in Editor" on the source scene, we can easily see just the ones we've added:
    - <img width="800" alt="adding_road_lanes" src="https://github.com/user-attachments/assets/6088ccfa-6e10-4856-b779-932d83620689" />
1. Return to your source full scene, and you should find your custom model in place ready to go. Or, if you were creating this scene from scratch, you're now able to drop it into another scene and move it around until is snaps to other open RoadPoint's. Either way, this is now a reusable scene!
    - <img width="629" alt="final_demo" src="https://github.com/user-attachments/assets/0684f031-19de-4d9f-9092-b751df97522f" />

# Going further

This above example worths the same for any RoadContainer, including those that have more than just two edge RoadPoints. That means this is a great way to create custom geometry for your intersections, something the plugin is not highly capable of doing just yet.

# Tips

If you are mocking up an intersection which requires some "internal" RoadPoints, be sure to mark them as "terminated" so they are not considered edges from the standpoint of the RoadContainer. If you don't do this, it would be possible to snap and connect other roads to the one lane edge below closest to the viewport camera:

<img width="937" alt="sample-terminated" src="https://github.com/user-attachments/assets/e24c961a-e134-4b57-a8c7-f301687029cc" />
