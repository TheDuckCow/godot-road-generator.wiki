Learn how to use the integration with Terrain3D. Expanded video tutorial planned.

## High level setup

1. Make sure to have both Terrain3D and the Godot Road Generator installed
2. Add the following nodes to your 3D scene, searching for them in the Add Node menu:
   - `Terrain3D`
   - `RoadManager`
   - `RoadTerrain3DConnector`
3. Update the export vars of the connector node to point to the corresponding nodes
4. Configure your settings on the connector node, such as how much falloff you want or how much margin to the side of the nodes you'd like
5. If you want to create roads which tunnel into the terrain (such as after creating holes) or have bridges which don't bring the geometry up to the road itself, then disable the `flatten_terrain` tickbox on all RoadPoints which surround the segments of roads which should not influence the terrain.
   - Making a bridge? Be sure to assign an underside geo value of greater than 0 for the same RoadPoint nodes for which you disable flatten geo


View more of a live demo here:
https://bsky.app/profile/wheelstealgame.com/post/3lv4uwjdh722m

Example outcome using these guides, and node setup:

<img width="1022" height="357" alt="connected-setup" src="https://github.com/user-attachments/assets/37de1de1-54ac-444e-889f-4baefd18d64f" />


## Known limitations

- The biggest one: **there is no undo/redo for modifications done to the terrain itself!** While you can do/undo road node changes themselves, flattened terrain is not. Be mindful of when you save your scene and use source control to help track changes in the meantime.
- As a consequence to the above, you may want to disable auto refresh on the connector node when inserting new RoadContainer intersections, since you have to move them and snap them into place. You can force a refresh of all terrai by using the Refresh Roads button from the Roads menu in the 3d view when any Road Generator node is selected
- Sometimes the edges and falloff created by the terrain integration isn't fully smooth, consider using the smoothing brush on terrain 3d after performing flattening to improve how it looks after
- Roads with lateral twisting or high enough height level changes between sibling roadpoints may not perfectly snap the terrain underneath, try reducing the extreme angles or turn off flatten geo for these roadpoints to edit manually further once in a final position