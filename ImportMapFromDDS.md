Imports a map from dds file and allocates the required memory

## Options

### Boolean

* `-even`: the grid of the map is defined to be even (if not defined, the map is uneven).
* `-replacemap`: Replaces the map, if already existing.
* `-nogeometry`: No geometry is created (no quad list, no points, no triangles, etc.). This map cannot be used for mesh production.

### Values

* `-name` [optional, default=`_heightmap`]: the name of the new map.
* `-filename`: the name of the dds file. If no file name is given, the extraction is done from the memory [only for very specific internal cases].
* `-x1`, `-y1`, `-x2`, `-y2`: the coordinates (in game units) of the lower left and upper right corner of the map.
* `-zscale` [optional, default=1.0]: scale of the z-axis, i.e. scale of the discrete map height (of the bitmap) and the z-axis in game units