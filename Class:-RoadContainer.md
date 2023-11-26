A RoadContainer is analogous to a single "road", containing two or more RoadPoints, and is a child of RoadManager (or, the scene root, if a saved subscene)

## Usage

These nodes should always be children (direct or indirect) of a RoadManager. This way, settings on the RoadManager propagate down to all RoadContainers, and functions like "Refresh all roads" can properly work on all RoadContainers in the scene.

Once a RoadContainer is selected, you can add RoadPoints by either going to the Roads menu ("2x2 Road" or "RoadPoint"), or by entering the Add mode of the plugin. You can do this by pressing the green + icon in the 3D viewport panel, similar to that of a 3D Path. You can now click to add more RoadPoints as children of this container.

Be aware that a RoadContainer is a spatial, so you can rotate or translate the entire RoadContainer as one chunk. You are no recommended to scale RoadContainers or their children. Use the "RoadWidth" property if you want to change the physical size of Roads.

A RoadContainer also defines the material for all of its children RoadPoints. You can drop in any material resource you like. A template in the project is provided if you want to make custom road textures. Note that a specific texture layout is used in order to accomplish procedural texturing.

### Public functions

The following are functions that may be useful to call during runtime:

**rebuild_segments(clear_existing=false)**: The main function to reconstruct all geometry for this RoadContainer. This should be automatically called when relevant via plugin "dirty" flags, but if `RoadManager.auto_refresh` is off, you may want to call this to rebuild everything to construct the visual and collision meshes.

**update_edges**: Update export variable lengths and counts to account for connection to other RoadContainers. The "Edges" variable is an array of RoadPoints with only one connection, meaning the represent the start or end of a road, and thus are eligible to be the "edge" of this RoadContainer and aligned with the "edge" of another RoadContainer. This is called and maintained automatically by the plugin, but in some cases you may need to forcefully ensure it's updated when dealing with creating connections between different RoadContainers.


## Settings

**Script Variables**

- **material_resource**: The material to add to the RoadSegment meshes (which are placed between RoadPoints on the fly)
- **density**: Determines the distance in meters between loopcuts of a RoadSegment mesh. A lower number means a higher poly mesh and smoother curves. See `bake_internal`  described [here](https://docs.godotengine.org/en/stable/classes/class_curve3d.html#property-descriptions).
    - Note: This value is set to -1 by default, indicating it will inherent from the parent RoadManager's set density.
- **use_lowpoly_preview**: If enabled, will use lower density roads in viewport while a transform is in progress. The full poly mesh will be used as soon as the placement is complete.
- **generate_ai_lanes**: If enabled, RoadLane paths will be added to represent each lane of the roads being constructed for the RoadSegment child(ren) of this RoadPoint. Its primary use is for AI path following of a specific lane, including merges/splits.
- **ai_lane_group**: Optional field to auto assign generated RoadLanes to a group of this name on runtime. Useful if you need to fetch all available RoadLanes.
- **debug**: Enables additional debugging output information.
- **Draw Lanes Editor**: Automatically display the sawtooth visual for all RoadLanes in the editor. Will do nothing, if `generate_ai_lanes` is not enabled.
- **Draw Lanes Game**: Automatically display the sawtooth visual for all RoadLanes in the game runtime. Will do nothing, if `generate_ai_lanes` is not enabled.
- **debug_prior**: Internal debugging tool to snap a curve object to 3D view of selection, may be removed in the future
- **debug_next**: Internal debugging tool to snap a curve object to 3D view of selection, may be removed in the future

Export variable arrays: The following **should not be manually edited**. They are for private use only by the plugin, allowing the connection between containers even of scenes saved to different scene files. You can inspect them, however, to see how connections between different RoadContainers are set up.

- **edge_containers**: Paths to other containers, relative to this container (self)
- **edge_rp_targets**: Node paths within other containers, relative to the *target* container (not self here)
- **edge_rp_target_dirs**: Direction of which RP we are connecting to, used to make unique key along with the edge_rp_targets path above. Enum value of RoadPoint.PointInit
- **edge_rp_locals**: Node paths within this container, relative to this container
- **edge_rp_local_dirs**: Local RP directions, enum value of RoadPoint.PointInit

