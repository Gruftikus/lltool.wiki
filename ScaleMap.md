Scales the entire map using various filters as provided by [imageresampler](https://code.google.com/p/imageresampler/).

## Options

### Boolean

* `-rgb`: forces scaling like a color map.

### Values

* `-map` (optional, default=`_heightmap`): the source map.
* `-name` (optional): the target map. If not set, the source map is replaced.
* `-sizeX`, `-sizeY` (optional): the new size (or use `-factor`)
* `-factor`: the scaling factor.
* `-filter`, one of these filters:
  * "box"
  * "tent"
  * "bell"
  * "b-spline"
  * "mitchell"
  * "lanczos3"
  * "blackman"
  * "lanczos4"
  * "lanczos6"
  * "lanczos12"
  * "kaiser"
  * "gaussian"
  * "catmullrom"
  * "quadratic_interp"
  * "quadratic_approx"
  * "quadratic_mix"
* `-gamma`: gamma correction of the source.