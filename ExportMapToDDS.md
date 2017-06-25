Exports the map `-map` to a dds file

## Options

### Boolean

* `-noAdaptiveBlocks`: Always use 4x4 blocks instead of up to 8x8 macroblocks.
* `-MakeMips`: Generate mips.

### Values

* `-map` [optional, default=`_heightmap`]: the source map name.
* `-filename` [optional, default=`map.dds`]: the name of the dds file (with the suffix).
* `-crop` [optional]: Sets the width and height to this value (no scaling is done!)
* `-bitrate`: Specify desired CRN/DDS bits/texel, from [.1-8]
* `-quality`: Specify DDS quality level factor, from [0-255]. When writing .DDS: `-bitrate` or `-quality` enable clustered DXTn compression.
* `-format`: Output file's format: `DXT1`, `DXT1A`, `DXT3`, `DXT5_CCxY`, `DXT5_xGxR`, `DXT5_xGBR`, `DXT5_AGBR`, `DXN_XY` (ATI 3DC), `DXN_YX` (ATI 3DC), `DXT5A` (ATN1N). If no output format is specified, this example uses either `DXT1` or `DXT5`.
* `-swizzle`: Exchanges 2 channels, the value are the 2 characters for these channels (e.g. red and green, `rg`)
