Sets vertex points at a specific height `z` with a defined granularity (`x`, `y`). This feature can be used to improve e.g. coast lines.

Basically, the algorithm scans the selected region grid point by grid point and put, whereever it crosses the selected height `z` a new vertex point. To place this new vertex point, 2 methods are available: a linear interpolation between the 2 grid points (with the option `-linear`), this is fast, but might be unprecise. The other method is to scan the area between the 2 grid points pixel by pixel.

`_mindistance` is preserved, for the distance to existing points in any case, for the distance to the cell grid if `_cellsize_x` and/or `_cellsize_x` is defined. In that case, for the grid scan in x-direction, the distance to the y-lines is preserved, and vice verse. For the distance to the scan line to the cell lines itself the user has to take account of (with `-x`/`-offset_x` and `-y`/`-offset_y`, respectively).

## Options

### Boolean

* `-findmin`, `-findmax`: Finds the absolute minimum between 2 contour points. Helps to prevent the "shallow water" problem, i.e. flat triangles directly connecting opposite coast lines.
* `-minmaxgrid`: the granularity step for the min/max search in map point units.
* `-onlyintracell`: Use `-findmin` and `-findmax` only if one stays in one single cell. Both `_cellsize_x` and `_cellsize_x` must be defined in this case.
* `-setmin`, `-setmax`: sets also the corresponding grid points if below (above) `z`.
* `-linear`: see above.

### Values

* `-x`, `-y`: defines the grid.
* `-offsetx`, `-offsety`: defines the offset to the grid. Can be used to define "zick-zack"-lines.
* `-z`: the height of the contour line.

## Global variables 

* `_mindistance`: minimal distance kept to the cell borders and existing vertex points.
* `_cellsize_x` and `_cellsize_x`: size of the cells (see above).

## Example

    ContourLine -x=100 -y=100 -z=1000 -offsetx=0 -offsety=0 

![example](https://lh5.googleusercontent.com/-O3Qst1Nbef0/UY9RThEqm8I/AAAAAAAAJks/uThdw8_Va_A/w1056-h558-no/contour.jpg)

![example](https://lh3.googleusercontent.com/-tAeswW_VFd0/UY_d5Is7cNI/AAAAAAAAJrE/Py78MO-6eIU/w1057-h538-no/contour2.jpg)