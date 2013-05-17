Used to improve the silhouette seen from a view point.

`_mindistance` is preserved, for the distance to existing points in any case, for the distance to the cell grid if `_cellsize_x` and/or `_cellsize_x` is defined. 

## Options

### Values

* `-x`, `-y`: coordinates of the view point (in world units).
* `-dist`: distance of the end of the seek lines (see sketch below)
* `-keepout`: minimal distance for maximum search.

## Details

![example](https://lh5.googleusercontent.com/-q7wd1Z1xgSM/UZXhwCz28XI/AAAAAAAAKZ8/u5R1S2DOsTY/w600-no/panorama_sketch.jpg)

## Global variables 

* `_mindistance`: distance between the silhouette vertex points and minimal distance kept to the cell borders and existing vertex points.
* `_cellsize_x` and `_cellsize_x`: size of the cells (see above).

## Example

    Panorama -x=-9000 -y=9000 -dist=100 -keepout=1000

![example](https://lh4.googleusercontent.com/-4LgAmm4eNao/UZXfADIj4hI/AAAAAAAAKZo/NXH2UzuaGQM/w1218-h659-no/panorama.jpg)