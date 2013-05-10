This command can be used to improve the quality of mountain peaks. In a first step, each circle with the radius scanradius the highest point is scanned. Once the highest point has been identified, the density will be set to `insideval` in a circle with the defined `radius` around this peak, and to `outsideval` around this circle. This is repeated for each point found in the selected region.

For common option see the [basic algorithm page](Algorithm Basics). The default map name is `_heightmap`.

## Options

### Boolean

* `-linear`: use a linear interpolation between `insideval` and `outsideval` instead of fixed values.

### Values

* `-lowest`: No scan below this height.
* `-insideval`: value inside the `radius` (or at the peak if `-linear` is used)
* `-outsideval`: value outside the `radius`
* `-radius`: the radius
* `-scanradius`: distance of scanning.

## Examples

    AlgPeakFinder -radius=1500 -scanradius=2000 -lowest=0 -insideval=1 -outsideval=0.30

![example](https://lh5.googleusercontent.com/-VB-7V7FQu3I/UXPWbv0jf4I/AAAAAAAAAdI/36kJGqdBh_8/s921/algpeakfinder.jpg)