Places automatically a number of vertex points in the selected region by using the [Monte Carlo Method](http://en.wikipedia.org/wiki/Monte_Carlo_method). This means, a density defined by an algorithm collection is converted into a density of vertex points.

## Options

### Boolean

* `-max`: if enabled, the number of vertices in the selected region will be filled until `-n` is reached.

### Values

* `-map` [optional, default=`_heightmap`]: name of the map.
* `-n`: number of vertices to be placed, or number of vertices in the region.
* `-alg` [optional, default=`_heightmap_alg`]: algorithm collection to define the density matrix.
* `-cutoff` [optional, default=10]: cutoff of density values above the mean. Used to get rid of artefacts.

## Global variables 

* `_cellsize_x`, `_cellsize_y`: the cellsize grid. 
* `_mindistance`: minimal distance between 2 vertices which will not fall below.
* `_mindistance_grid`: minimal distance to the cell grid.
* `_density_threshold` [default=95]: Maximal density (=space used by the `_mindistance` keepout area) of the vertex points in percent
