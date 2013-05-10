Applies the [diamond square algorithm](http://en.wikipedia.org/wiki/Diamond-square_algorithm) for map extension and landscape creation. An algorithm collection can be used to modulate the dynamic range of the delta and therefore allows to define the basic land properties.

## Options

### Values

* `-map` [optional, default=`_heightmap`]: name of the map to be extended
* `-alg` [optional]: name of the algorithm collection
* `-range`: dynamic range of the delta
* `-offset` [optional, default 0.0]: shifts the delta range by a fraction. `-offset=1.0` will only shift the height points up, `-offset=-1.0` down.

## Example

    CreateMap -widthx=2 -widthy=2 -x1=-10000.0 -y1=-10000.0 -x2=10000.0 -y2=10000.0 -zscale=1
    CreateAlgCollection -name=ds
    AlgRadial -alg=ds -x=0 -y=0 -near=3000 -far=8000 -nearval=1 -farval=0.2
    
    DiamondSquare -range=15000 -alg=ds -offset=0.7
    DiamondSquare -range=7600 -alg=ds
    DiamondSquare -range=4000 -alg=ds
    DiamondSquare -range=1250 -alg=ds
    DiamondSquare -range=750  -alg=ds
    DiamondSquare -range=320  -alg=ds
    DiamondSquare -range=150  -alg=ds
    DiamondSquare -range=80   -alg=ds
    DiamondSquare -range=40   -alg=ds
    DiamondSquare -range=20   -alg=ds

![example](https://lh3.googleusercontent.com/-y5_0TY2Jhtk/UWmYv7a6GoI/AAAAAAAAAHk/Xd6DxD04e-g/w795-h428-p-o/diamondsquare2.jpg)