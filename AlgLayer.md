Defines a constant value inside a layer between `-zmin` and `-zmax`, and another one outside of the defined layer.

For common option see the [basic algorithm page](Algorithm Basics). The default map name is `_heightmap`.

## Options

### Values

* `-zmin`: lower boundary of the layer (in world units)
* `-zmax`: upper boundary of the layer (in world units)
* `-insideval`: density value inside the above-defined layer.
* `-outsideval`: density value outside the above-defined layer.

## Example

    CreateMap -widthx=2000 -widthy=2000 -x1=-10000.0 -y1=-10000.0 -x2=10000.0 -y2=10000.0 -zscale=1
    AlgEquation -alg=eq -equation="x"
    SetHeight -z=-1000 -alg=eq
    ...
    AlgLayer -zmin=-5000 -zmax=5000 -insideval=1 -outsideval=0.2

![example](https://lh6.googleusercontent.com/-q6Em5N5eFiI/UXN3h2iXbKI/AAAAAAAAAbo/uNlZlzPK70s/s921/alglayer.jpg)