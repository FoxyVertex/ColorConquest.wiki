# Colored Blocks
To add colored blocks that are not editable by shooting them with a color gun, add an object to the blocks class with these custom properties:
* float alpha - between 0(transparent) and 1(opaque)
* int blue - between 0 and 255
* int green - between 0 and 255
* int red - between 0 and 255

To add colored blocks that are editable by shooting them with a color gun, do the exact same as above except for which layer to add the block to. Add them to the EditableBlocks layer.
# Moving Blocks
_For positions, I use colors and ignore alpha because they have four values per single property._
You define a path for movement that repeats by creating as many waypoints as you need for the path. The naming convention for each waypoint is waypoint# where # is replaced by the waypoints number in the order of the path. You can have as many waypoints as you want, but you need to have the succeeding number for the path creator to detect it. Put these objects in the pathMovingBlocks layer. The width and height of the object must be divisible by the tile width and height respectively. You also must provide the texture coordinates from the tilemap if you want to have a texture for the object. This would be specified by the variables tileMapX and tileMapY. If you want this to have a color, add the properties from the Colored Blocks section.
Properties:
* color pathPoint#
  * Red is the X value 
  * Green is the Y value
  * Blue is the speed at which the object will travel to this waypoint
* int tileMapX - specifies in tile units not in pixels
* int tileMapY - specifies in tile units not in pixels