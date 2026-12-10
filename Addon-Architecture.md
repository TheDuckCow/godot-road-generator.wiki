This page provides a high level architecture of the addon, and philosophies, of this adodn - aiming to provide clarity over questions like:

- How splines get turned into geometry
- How intersections are defined and managed
- How individual path-follow lanes relate to 

Being high level, it doesn't get into code-line specifics, but does reference classes and nodes by names.

*Anything not clear? Just ask on discord or mention in a github comment, and this overview could be expanded further*

# Data model to mesh generation

The most important point is defining the data model. What are the most fundamental elements that the adodn presents to the user as control inputs? Different road managers / street building games approach this differently. For the Road Generator, the fundamental data element is the RoadPoint, meant to intuitively represent a cross-section of the road at one point in time. Its purpose is to be connected to, either to other RoadPoints or to RoadIntersections (which is why there's a common ancestor `RoadGraphNode` so they can contain the same "slots").

With a single roadpoint, we want to be able to define every possible property about road generation at that point in time. The number of lanes, width of those lanes, which directions each lane goes, and so on. 

Then everything else is about how you interpolate between two graph nodes.

## RoadSegments

This represents the space between two RoadPoints. It's a pure interpolation question. Most cases are simple, a should width of 1.0 on one side slowly grows to 2.0 on the other side. ANything that holds constant is just indeed constant. Every loop of generating new vertices and quads is simply representing all the properties about what verts to place in terms of blending between the % along this loop of vertices vs the next one along.

Where it gets a little trickier is when it comes to lane transitions. If one RoadPoint as 4 lanes, and another only has 2, the geometry has to match up somehow! Once again, we think about it like interpolation. Everywhere between the two roadpoints, there are necessarily (at least) two lanes which are transitioning from being full width to zero width. The vertices exist along the whole RoadSegment up until they get squeezed together (where they simply overlap). This greatly simplifies dealing with UV mapping, and aligns with the RoadLane creation strategy.

## Spline meshing

To extend on the above section, we create mehs geometry by sampling the bezier curve between two RoadPoints (RPA and RPB). This segment AB is pre-determined to have a certain number of integer loop cuts based on the "density" settings. Say we have a density of 1.0, that means a loop of vertices every 1.0m tracking along the curve. So we find each point along the curve, track 1.0m offset further along, determine the transform to use at this point (so we have both position and orientation about which way is forward vs to the side), then construct the verts/quads to the left and right, accounting for all the interpolation mentioned above.

## RoadIntersections

Unlike the space between two RoadPoints, a RoadIntersection acts as a sibling which can point to multiple RoadPoints. The datamodel is made ti be as separate from the mesh generation as possible, so that the mesh generation approach can easily be swapped out for one technique vs another. For instance, if you want to turn a simple 4-way intersection into a roundabout, it should be a matter of just slotting in a different resource which defines *how* to generate that intersection, rather than needing to recreate the connections and hold onto some higher level special data. 

(this does not apply to the prefab, hand modeled intersections - those just rely on the interfaces of a RoadContainer)

As of writing, only the ngon intersection exists. It's simply a triangle fan, where each triangle alternates between a RoadPoint edge (2 verts stretching out to the full width of the given RoadPoint defined edge), and between the RoadPoints are the triangles that just define the edges. A separate step goes through and creates the edge geometry, which instead of interpolating between the RoadPoint and intersection, rather do interpolation from one side of a RoadPoint to the corresponding side of each neighboring RoadPoint, so things like should width and gutter depths align.


# Road Lanes

Beyond generating meshes, the goal of the addon is to provide out of the box paths that let game actors target for path following. These are virtual, non mesh resources just used for this purpose (or for adding decorations).

Because the most fundamental data model for the addon is RoadPoints, it means that the actual travel lanes need to be generated. In most cases this is relatively straightforward, but in other cases this is trickier. A different data model that depended on drawing RoadLanes as the fundamental block (with additional properties) would have been an alternative approach.

## Lane transitions along RoadSegments

Alignment of lanes along a segment needs to align closely to the geometry generate, so the key point here is to first determine *how* lanes from one RoadPoint line up with the lanes on the other side.

If there's 1 lane of traffic going "forward" on both sides, there's nothing to interpret. If RoadPoint A has [R, F, F] meaning one reverse lane and two forward lanes, then RoadPoint B has [R, R, F, F], then there has to be some interpretation. We need to match up which "reverse" lane hooks up on one side to the other, while the other becomes an "add lane" which grows from a width of 0 on RoadPoint A's side up to full side on RoadPoint B's side.

In a previous section above, we said a transition between 2 and 4 lanes has "at least" 2 lanes which are growing from a width size of 0 up to full width on the other side. This is because there can be *multiple* transitions that happen at once. Take for example:

- RoadPoint A (RPA): [R0, F0, F1] where 0 means inner lane, and 1 means outter; and between R0 and F0 are double yellow lines
- RoadPoint B (RPB): [R1, R0, F0]

the total number of lanes is the same, but the actual traffic pattern on the street (thus, UV maps and quads to follow for street markings) are a bit more complicated. We treat this as two transitions that occur at the same time. This means in terms of the interpolation of position of a RoadLane point or the actual loop of geometry being created from RPA to RPB, we start with a 0-sized R0 lane on the RPA side the outside that grows until it is full sized and matches the outside "R1" on the RPB. Meanwhile, the opposite is happening on the forward side. F1 starts full width on RPA, but then shrinks down to zero-width so that both verts of that quad occupy the same spode as the outside quad edge of the F0 lane geometry (this F0 lane remained the same full width between both RoadPoins)

So that's the key - the algorithm in the repo currently makes a very hard coded assumption that changes in lane counts are always tracked from the outside-in. This means there is a technical limitation where we can only ever add or remove lanes on the outside, never from the inside. In theory if this lane-matching algorithm were adjusted, or some kind of annotation could be used to alter how the match up works, add lanes could happen arbitrarily within the middle of lanes, not just the outside and not even just along the inner edge 

## Intersection Lanes

Once again, the primary input for generating geometry is the RoadPoint, not individual RoadLanes. This means that the geometry inherently doesn't follow the lanes, but rather lane alignments are made to follow the mesh generation. Perhaps this could be done better with a path-first approach.

In the meantime, it means heavy emphasis goes to the algorithm for how we decide what lanes and branches extend from each RoadPoint, since simply connecting every incoming lane to every outgoing lane would be both excessive in path creation, but horrible in terms of actual traffic (think: a driver going straight through but transitions from the far left to the far right lane, can't have that!)

To make a long story short, we rely on the user signaling how lanes should hook up using a few hueristics, which have various thresholds for how one transitions to the other:

- Identify paired RoadPoints - incoming lanes for one RoadPoint determine what is the best matching opposite side RoadPoint to mark as the "default way through", and will primarily aim to connect all of its middle lanes to all of those outgoing lanes.
- This relies on a combination of distance and difference in angles of rotation. So even if RPA more closely points at RPB, but they are at 90º angles, while RPC and RPA are at more like 5º angles and only a modest lateral projected difference apart, RPA will choose to pair with RPC instead of RPB for more natural, less extreme angles
- Pairings are not bidirectional, so RPB could end up deciding it has a *different* default lane it goes to on the other side (perhaps RPD is a more exact match in lane count and angle). 

Because there's no universal correct way to construct lanes, and even the real world can be messy and inconsistent, in the future we'll likely aim to have a lower level RoadLane connection tool that would allow you to override the default behavior to manually route the pairings of RoadLanes.

# Mesh generation life cycle

So how and when are meshes created? When the primary input is the RoadPoint, who decides when to generate a new mesh? The Road Generator chooses to follow a greedy method for generating meshes, along with a mechanism to mark segments as being dirty to be cleaned up in the future. This has a few benefits and gives clarity:

- Only one owner for who actually generates meshes: the RoadContainer. 
- By using dirty markation, it means any node or action can signal that a change has been made and thus a segment of road needs to be regenerated, but they aren't directly invoking that - it's scheduled. It's pretty common that one high level operation can result in several substeps that on their own would mark a segment to need regeneration. By using this flag, we avoid unnecessary repeat generations.
- Then, because only the RoadContainer is only one which actually performs the construction of RoadSegments over its children, it can ensure it does so in a way that avoids doing rework
- When filling out the entire road network, the greedy algorithm means we can easily iterate over RoadPoints to identify all segmetns that touches that roadpoint should be constructed at once. For any roadpoint, if one edge or the other was already generated, and it's not marked as dirty, then just skip it! This means we don't have to fret or take too much careful tracking of which specific segments have been generated and are left to be generated, or putting extra work to avoid repeat generations (e.g. processing RPA generating the ABseg, and then later attempting to be careful to not have RPB trigger the ABseg already created when processing RPA - instead, we just processing RPB and it just skips the call to generate ABseg since it already exists and neither RPA nor RPB are dirty).
