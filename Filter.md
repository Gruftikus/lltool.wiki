Flattens the selected map `-map`.

## Options

### Boolean

* `-MakeDerivatives`: create the derivative maps for the filtered map. See also [MakeDerivatives](MakeDerivatives)
* `-use16bit`: uses 16 bit numbers (quasi-shorts with a dynamic range of -122880 to 122880) instead of 32 bit floats for the filtered derivative maps.
* `-overwrite`: overwrites the original map
* `-rgb`: Scales an rgb(alpha) map (each color is scaled independently)

### Values

* `-map` [optional, default=`_heightmap`]: the source map name.
* `-name` [optional]: the name of the resulting filtered map (ignored if `-overwrite` is used). If not defined, the source map name + `_filtered` is used.
* `-n`: radius of the flattening. Computing time goes quadratically with `-n`.