Exports the map `-map` to a dds file

## Options

### Boolean

* `-noAdaptiveBlocks - Always use 4x4 blocks instead of up to 8x8 macroblocks

### Values

* `-map` [optional, default=`_heightmap`]: the source map name.
* `-filename` [optional, default=`map.dds`]: the name of the dds file (with the suffix).
* `-bitrate`: Specify desired CRN/DDS bits/texel, from [.1-8]
* `-quality`: Specify DDS quality level factor, from [0-255]. When writing .DDS: `-bitrate` or `-quality` enable clustered DXTn compression.


