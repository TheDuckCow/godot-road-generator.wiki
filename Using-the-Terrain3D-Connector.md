Learn how to use the integration with Terrain3D. Expanded video tutorial planned.

## High level setup

1. Make sure to have both Terrain3D and the Godot Road Generator installed
2. Add the following nodes to your 3D scene, searching for them in the Add Node menu:
   - `Terrain3D`
   - `RoadManager`
   - `RoadTerrain3DConnector` (you can add this from the Roads menu if you have the RoadManager selected)
3. Update the export vars of the connector node to point to the corresponding nodes (this is done automatically if you used the Roads menu above)
4. Configure your settings on the connector node, such as how much falloff you want or how much margin to the side of the nodes you'd like
5. If you want to create roads which tunnel into the terrain (such as after creating holes) or have bridges which don't bring the geometry up to the road itself, then disable the `flatten_terrain` tickbox on all RoadPoints which surround the segments of roads which should not influence the terrain.
   - Making a bridge? Be sure to assign an underside geo value of greater than 0 for the same RoadPoint nodes for which you disable flatten geo
6. Did you have roads setup before configuring the connector? Flatten all of your terrain in one go by selecting the RoadManager, going to the 3D toolbar's Roads menu, and then hitting refresh


View more of a live demo here:
- Automatic setup from menu: https://bsky.app/profile/theduckcow.com/post/3mdwo4bzcr22w
- Example editor use: https://bsky.app/profile/wheelstealgame.com/post/3lv4uwjdh722m

Example outcome using these guides, and node setup:

<img width="1022" height="351" alt="connected-setup" src="https://github.com/user-attachments/assets/b2cb12e7-8379-467e-bb3a-486801f2fe36" />


## Tips to increase performance

The terrain3d integration is a fairly straightforward but brute force integration, in that whenever you make a change, it has to iterate over all points of the heightmap of terrain3d to calculate placement and falloff. It's smart enough to only modify the chunks/terrain near the bounding box of the relevant change, but if you press refresh-all on a RoadContainer or the RoadManager, it'll have to refresh every chunk that is near the bounding box of each individual road segment. In many cases, it's helpful to roughly place roads, enable the auto refresh on the terrain (do minor terrain cleanup/smoothing), and then turn it off so that next time you can freely adjust roads without any slowdown.

<img width="507" height="406" alt="Image" src="https://github.com/user-attachments/assets/bc615da7-a1d9-4ade-9237-56329d4b6116" />

To get the benefit of placing RoadPoints with terrain collisions, set the Terrain3D (even if just temporarily) to use full editor collisions, otherwise placing new RoadPoints will use the height of the prior point or RoadContainer location:

<img width="255" height="213" alt="terrain-collisions" src="https://github.com/user-attachments/assets/6b68da80-b22c-4449-892a-dcab99d5aa2c" />

## Known limitations

- The biggest one: **there is no undo/redo for modifications done to the terrain itself!** While you can do/undo road node changes themselves, flattened terrain is not. Be mindful of when you save your scene and use source control to help track changes in the meantime.
- As a consequence to the above, you may want to disable auto refresh on the connector node when inserting new RoadContainer intersections, since you have to move them and snap them into place. You can force a refresh of all terrain by using the Refresh Roads button from the Roads menu in the 3d view when any Road Generator node is selected
- Sometimes the edges and falloff created by the terrain integration isn't fully smooth, consider using the smoothing brush on terrain 3d after performing flattening to improve how it looks after
- Roads with lateral twisting or high enough height level changes between sibling roadpoints may not perfectly snap the terrain underneath, try reducing the extreme angles or turn off flatten geo for these roadpoints to edit manually further once in a final position
  - Under the settings section, you can also try turning on the Raytracing mode (or Both) to ensure at least the terrain directly underneath the road is flush up to the road. This raytraced mode does not work with procedural intersections however.

