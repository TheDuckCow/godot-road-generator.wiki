 # Reference Road Tools

This doc serves as an ongoing reference for how other road tools - either games, plugins, or standalone software - approach various authoring tools.

This compilation is used for reference while thinking about UX in the Godot Road Generator Addon, but certainly could be useful for anyone considering making their own road authoring solution.

High level index:

- [UX interactions](#ux-interactions)
- [Tools referenced](#tools-referenced)


# UX interactions

Each section below is one "interaction type", and the various ways different tools approach it.


## Primary UX structure

How do the elemental parts of the tool look? How are points (if that's the primary mechanism) appear? What is exposed to the user vs what is hidden?

## Initial setup

How do you get started, what comes out of the box? Is it a point, preset track, or otherwise?

## Adding another segment/point

How do you extend your road out the next bit of the way

- Unity spline package tutorial - [See here](https://youtu.be/ZiHH_BvjoGk?si=CmXELCL5CxbzhAo6&t=454) 
  - Appears like you either hold and drag out a piece, or you click on the initial gizmo to enter a placement mode; shows a curved line to help imply the curvature of the road, which is nice, without it being a full preview of the road to be added.

## Connecting two open segments together

- BallisticNG:
  - Press c to "close", in the demo video here, they first show moving the two points rather close together. 

## Creating intersections

- EasyRoads3D:
  - Moving an already connected RoadPoint on top of another already connected RoadPoint to construct an intersection: https://youtu.be/fIcdU8AveXA?si=oFRX6wYolbTd5rCY&t=1379
  - Visualized with a blue circle when the two are overlapping already
- BallisticNG:
  - Seems to be purely a radius based check for RoadPoints; once two of them are close enough, it just auto starts treating it like an intersection. No confirmation, just shown immediately; "destruction" occurs as soon as the point is moved far enough away. Not sure what happens when you move points away later, if it respects the original connection or remaining connections primarily.
  - But, it almost doesn't look like it *requires* you to be near an actual other point to make an intersection. Feels very flexible, because it doesn't force you to *create* points just to define a junction.
  - Demo video [timestamp here](https://youtu.be/oJ-5hBHHfDk?si=fmjsanEmzHKE0EWI&t=105)

## Adjusting road profile

e.g. twisting/tilting, changing road lane counts, road width.

- BallisticNG
  - [See here](https://youtu.be/oJ-5hBHHfDk?si=cxK1yfmcEZmSYhuZ&t=292) how they switch to a tool mode that lets you adjust the road width, based on selection (seems like you could have one or more selected). Allows you to adjust profile into road intersection this way.
  - And [over here](https://youtu.be/oJ-5hBHHfDk?si=4CdVC6XpTkx7JDzB&t=342) for the tilt mode, kind of nice to select one or more points and just drag a mouse to tilt, rather than having to use transform gizmos (which may or may not already be in "local mode")



# Tools referenced

- [BallisticNG](https://store.steampowered.com/app/473770/BallisticNG/)
  - Steam game with a track editor, first published 2018 - kudos on the Overwhelmingly Positive! 
  - Sample [tutorial here](https://youtu.be/oJ-5hBHHfDk?si=fmjsanEmzHKE0EWI) in particular
- [EasyRoads3D](https://assetstore.unity.com/packages/package/469), [youtube channel](https://www.youtube.com/@unityterraintools)
  - Unity plugin with both paid ($45 in 2026 in USD) and free versions plus a few paid asset extensions
- Unity spline package tutorial - [Road tutorial](https://www.youtube.com/watch?v=ZiHH_BvjoGk)
  - This is not really an addon, but a sample of how to create a road system and individual classes
