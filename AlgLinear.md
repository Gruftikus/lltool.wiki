Defines a linear value between `zmin` and `zmax`. The density is `zminval` at `zmin` and below, and `zmaxval` at `zmax` and above.

For common option see the [basic algorithm page](Algorithm Basics). The default map name is `_heightmap`.

## Options

### Values

* `-zmin`: lower boundary(in world units)
* `-zmax`: upper boundary(in world units)
* `-zminval`: density value at `zmin`.
* `-zmaxval`: density value at `zmax`.

## Example

    CreateMap -widthx=2000 -widthy=2000 -x1=-10000.0 -y1=-10000.0 -x2=10000.0 -y2=10000.0 -zscale=1
    AlgEquation -alg=eq -equation="x"
    SetHeight -z=-1000 -alg=eq
    ...
    AlgLinear -zmin=-10000 -zmax=10000 -zminval=0 -zmaxval=1

![example](https://lh3.googleusercontent.com/-lBClb4TpVWE/UXN0pJZXQOI/AAAAAAAAAbc/rNhb9UnQUf8/s921/alglinear.jpg)