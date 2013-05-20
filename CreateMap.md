Creates a map and allocates the required memory

## Options

### Boolean

* `-even`: the grid of the map is defined to be even (if not defined, the map is uneven)
* `-rgb`: makes a color map.

### Values

* `-name` [optional, default=`_heightmap`]: the name of the new map.
* `-widthx`, `-widthy`: the dimensions of the map in pixel.
* `-x1`, `-y1`, `-x2`, `-y2`: the coordinates (in game units) of the lower left and upper right corner of the map.
* `-zscale` [optional, default=1.0]: scale of the z-axis, i.e. scale of the discrete map height (of the bitmap) and the z-axis in game units

## Examples

The following example creates a heightmap with a size of 10x10 pixels:

    CreateMap -widthx=10 -widthy=10 -x1=-10000.0 -y1=-10000.0 -x2=10000.0 -y2=10000.0 -zscale=1
