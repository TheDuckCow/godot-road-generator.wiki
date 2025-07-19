RoadLaneAgents are helper classes for vehicles navigating along RoadLanes created by this addon.

The RoadLaneAgent is inspired by the NavigationAgent, but does not actually inherit it since navigation is entirely based on curves (RoadLanes) instead of navigation meshes. In a similar fashion, this class isn't responsible for applying movement to bodies directly, but is referenced by a parent "actor". This allows for flexible use cases ranging from physically simulated vehicles, to no-collider "on rails" implementation of traffic and player controllers.

## Using the RoadLaneAgent class

### Scene structure

<img width="385" height="103" alt="scene-structure" src="https://github.com/user-attachments/assets/47cd2ebd-f9e7-4ba6-9572-cce93f84f704" />

A RoadLaneAgent extends the Node class, not Node3D. Thus, it needs to be a child of a Node3D (such as a RigidBody3D node or CharacterBody3D)  who is responsible for actual vehicle motion. The child agent is just used as a utility by the parent actor Node3D. This parent node can be placed anywhere in the scene so long as the road_manager_path is specified on the RoadLaneAgent. If the agent is a (grand)child of a RoadManager, then the road_manager_path path will automatically be assigned. This node does not need to be a child of an actual RoadLane, but there is no harm in doing so.

### Movement

See demo projects below for more details, but the key idea is that each RoadLaneAgent keeps track of its position along a RoadLane, and handles the transition from one lane to the next. When we apply "movement" along a RoadLane, it is simply calculating where the next position *would* be if tracking exactly along the active RoadLane. This does not actually move the vehicle ("actor" as referred to below), but rather return a reference point.

1. First identify the nearest lane to assign as active with `assign_nearest_lane()`, or assign one manually using `assign_lane(RoadLane)`
2. Find the nearest point on the `active_lane` using `get_closest_path_point()`and start moving the actor towards this point
3. Once "in the lane", track future movement along the RoadLane using `move_along_lane(move_distance)` and `test_move_along_lane(move_distance)`
4. Actors must implement their own intersection handling or other scenarios when there are multiple RoadLanes to choose from; over time, the addon aims to provide out of the box solutions for these use cases

Examples showing the on-rails actor performing transitions from the end of one lane onto the next:
![lane-change](https://github.com/user-attachments/assets/cd313d9f-9e0a-45e0-9f5f-30478dc310df)

The above steps generally work for different kinds of actors:
- Actor on rails:
  - Step 2 is simplified by directly snapping the vehicle to the lane
  - After `move_along_lane(move_distance)` is called, the new 3D position of the vehicle is snapped to the new point immediately
  - By calling `move_along_lane(move_distance)` directly, movement to the next lane after the current ones ends happens automatically
- Physics/raycast-based actor:
  - Generally this actor is more likely to use `test_move_along_lane(move_distance)` to identify a point to track towards some amount of space in front of the vehicle, to give some time for smooth steering
  - More sophisticated, bend-anticipating steering algorithms may call this function with different offset to track multiple points in front of the actor
  - By calling instead of `move_along_lane`, you ensure you don't automatically update the active RoadLane reference
  - As the vehicle moves along the lane, the actor should call `close_to_lane_end(proximity, move_dir)` to see if they have reached the end of their current lane, and if so assign the next lane as active, such as via `assign_lane(current_lane.get_node(current_lane.lane_next))`


## Use case demos

See the following demo scenes which reference the same "RoadActor" who contains a RoadLaneAgent as a child. These examples enable traveling along roads "on rails" where the agents are exactly snapped to the RoadLanes without any use of physics or colliders.

- [Intersection demo with agents](https://github.com/TheDuckCow/godot-road-generator/tree/main/demo/intersections)
- [Procedural demo with agents](https://github.com/TheDuckCow/godot-road-generator/tree/main/demo/procedural_generator)

In the future, we will plan to have more examples integrating with physics-based vehicle controllers.


## RoadLaneAgent fields

- **on_lane_changed** (Signal): 
- **road_manager_path** (NodePath): Path to the RoadManager, which is used to help find lanes when disconnected
  - Directly assign this path to the scene's RoadManager instance, otherwise will assume it is in the parent hierarchy
  - Should refer to RoadManager nodes only
- **auto_register** (bool): Automatically register and unregister this vehicle to RoadLanes as it traverses
  - Useful to let RoadLanes auto-queue free registered vehicles when the lane is being removed, but likely should turn off for player agents to avoid freeing.
- **visualize_lane** (bool): Debug option to mark the current RoadLane visible in-game