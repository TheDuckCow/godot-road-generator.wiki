Use this page to quickly understand how to use the intersection prefabs provided with the addon

# Video demonstration

https://github.com/user-attachments/assets/1c9eb2f6-e338-45b4-906f-7d71564206e8

*Note, this video is outdated - more intersection types such as roundabouts now exist as of v0.9.1*

# Starting with an intersection

1. Make sure you have a RoadManager already in your scene
2. Go to the Roads menu with the RoadManager selected, and go into the dropdown for presets
3. Pick one of the prefab intersections (want to make your own? We've got a guide for that)
4. This will place it at the origin of the RoadManager, where you can then move it around as desired

# Starting with an existing road

1. Select any existing road node (RoadContainer, RoadPoint, RoadManager) and then go into the Roads menu in the 3d View
2. Go into the preset and pick the one you want to place
3. With this container added to the scene, drag it around until the side of the intersection you want to connect to your existing road overlaps or is close to the given RoadPoint - you should see a blue line appear
4. Release, and it should snap into place

# Moving or deleting intersections

Currently when you move a RoadContainer which has connections to other RoadContainers, whether prefab or defined in the same editing scene, it will sever all current connections (visualized via a red line).

In the future, the hope is to move adjacent dynamic RoadPoints along, but for now follow the steps below to repair your original connections:

1. Move your RoadContainer, noting which RoadPoints get severed [pic of this severing]
2. For each RoadPoint that was previously connected, you probably want to *delete* that RoadPoint and then select the next one in its chain
3. With the sibling RoadPoint selected, switch to the connection tool and hover over the side of the RoadContainer previously connected
4. Click, and a *new* RoadPoint will be added and automatically connected in the appropriate place
5. Repeat for each connection that got severed

You may find the tool not letting you connect back to the RoadContainer in some cases, due to outdated data. Try refreshing, reloading the project, and there after resetting the first 3 rows of export variables under the internal data section of the target intersection container.

In the future, automatic snapping of RoadPoints will make this easier.