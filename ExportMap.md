Exports the map `-map` to a bitmap

## Options

### Boolean

* `-compress`: uses a compression tool as defined by the variable `_dds_tool`

### Values

* `-map` [optional, default=`_heightmap`]: the source map name.
* `-filename` [optional, default=`map.bmp`]: the name of the bitmap (with the suffix).
* `-depth` [optional, default=24]: the depth of the bitmap, either 24 or 32.
* `-scale` [optional]: scale the height before output (leaves the original map untouched). This can be used if a floating point map has very small values i.e. less than 1.0 which means that they are indistinguishable in bmp mode. N.b. that a map which has 16 bits only has already discrete heights and therefore the scale might be useless.