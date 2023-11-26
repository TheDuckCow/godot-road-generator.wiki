You will be spending most of your time most likely using RoadPoints, either from code or in the UI.

## Usage

There are two main ways to update RoadPoints:


### Inspector pannel

All controls of a RoadPoint are available in the inspector panel. It is currently split into two sections.

**Edit RoadPoint section**

- **Select [Next/Prior] RoadPoint**: On press, will update your editor selection to be the next or previous RoadPoint
- **+ [Next/Prior] RoadPoint**: If the [last/first] RoadPoint is selected, then this button is displayed instead as a quick way to add another RoadPoint with the same settings.
- **+ icon**: Add another lane to this side of the road.
- **- icon**: Remove another lane from this side of the road.
- **Yellow ||**: This is not a button, just a visual indiecator separating the controls affecting the "reverse" (left side) controls from the "forward" (right side).


### 3D view widgets

A subset of the most convinient controls for a RoadPoint are available directly in the 3D view, via widgets.

**Lane count slider**

The blue dot at the edge of the road can be slid in and out from the RoadPoint to change the number of lanes for that RoadPoint. 

**Magnitude in/out**

The orange/red dot in the direct the road is going/coming from represent the bezier curve handler magnitudes. Pulling this handle further away from the center of the RoadPoint will result in a larger, smoother curve coming out of this RoadPoint.


## Edit RoadPoints from code

As long as you add a RoadPoint to a child a RoadContainer, you are free to do and change what you like out of the provided export variables. Most common operations will include:

```gdscript

# Add a RoadPoint
var new_rp = RoadPoint.new()

# Be sure to add as a child to a RoadContaineralready in your scene.
# You can fetch all RoadContainers via RoadManager's `get_containers()` function.
var container: RoadContainer
container.add_child(new_rp)

# Set the number of lanes: 1 reverse, 2 forward
new_rp.traffic_dir = [RoadPoint.LaneDir.REVERSE, RoadPoint.LaneDir.FORWARD, RoadPoint.LaneDir.FORWARD]

# Most importantly, you need to connect this roadpoint to some existing ones.
# Here, we're just getting the reference of some random existing point
var target_point: RoadPoint = container.get_children()[0]

# Connect them to each other, specifying which "side" of the RoadPoints should be connected.
# By connecting one RP's "next" to the following's "prior", you ensure that the flow/direction of RoadPoints is always in the same direction. Technically this shoudln't matter, but some edges can arise when pointing RP's in opposite directions.
var this_direction = RoadPoint.PointInit.NEXT
var target_direction = RoadPoint.PointInit.PRIOR
new_rp.connect_roadpoint(this_direction, target_point, target_direction)

# You can also do this in a low-level way, though is less recommended as it may get in the way of plugin internals:

target_point.next_pt_init = target_point.get_path_to(new_rp)
new_rp.prior_pt_init = new_rp.get_path_to(target_point)

# To disconnect a RoadPoint, you only need to specify which direction on this node you'd like to disconnect and the target's direction to disconnect. You need to specify the target's direction as technically the same RoadPoint could be both the PRIO and NEXT endpoint, if making a tight circle.

new_rp.disconnect_roadpoint(this_direction, target_direction)

```

### Public functions


## Settings

These are all export nodes directly from the RoadPoint script.

- **traffic_dir** (array of enums): The primary field which determines the number of lanes on the road. The panel buttons above as well as the 3D viewport widget simply hook in to edit this value to add or remove nodes of the according type.
    - Values must match the [Enum class LaneDir](https://github.com/TheDuckCow/godot-road-generator/blob/main/addons/road-generator/road_point.gd#L21).
    - Note: There is little or no functionality yet with the `BOTH` selection, and the `NONE` is functioanlly a no-op.
- **auto_lanes** (bool): Auto assign lane textures based on the sequence of traffic directions above. Most users will want to keep this setting on.
- **lanes** (array of enums): Do not edit if auto lanes is on, which is the recommended value. Can be used to manually override the texture used for a lane.
- **lane_width** (float): Change how wide (in meters) each lane of traffic is.
- **shoulder_width_l** (float): Define how wide the left ("reverse") shoulder is before the gutter bevel. If too large, will have visible texture stretching.
- **shoulder_width_r** (float): Define how wide the right ("forward") shoulder is before the gutter bevel. If too large, will have visible texture stretching.
- **gutter_profile** (2d vector): Define the shape of the tapered edge of the road. Vector represents the position to offset the vertex before extrusion.
- **prior_pt_init** (NodePath): Defines the next RoadPoint in the chain. If empty, then this is the en
- **next_pt_init** (NodePath): 
- **prior_mag** (float): Value is passed into the internal bezier curve "in" handle, aligned to the RoadPoint orientation. Making this value larger will make the the RoadSegment ease more into this RoadPoint from the prior RoadPoint.
- **next_mag** (float): Value is passed into the internal bezier curve "out" handle, aligned to the RoadPoint orientation. Making this value larger will make the the RoadSegment ease more into this RoadPoint from the next RoadPoint.
