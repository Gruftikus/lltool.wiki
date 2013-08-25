Adds a discontinuity line between the 2 vertex points, which are automatically added to the vertex list.

A discontinuity line splits the mesh along the line and uses for both parts (if discontinuity lines are crossing also more) of the mesh a different height. Therefore, vertices along the line exists multiple times at the same position (e.g. an lower and an upper one).

## Options

### Values

* `-map`: name of the map.
* `-x1`, `-y1`, `-x2`, `-y2`: coordinates of the first two vertices.

## Example

    CreateMap -widthx=11 -widthy=11 -x1=-10000.0 -y1=-10000.0 -x2=10000.0 -y2=10000.0 -zscale=1 
    ...
    CreateAlgCollection -name=eq
    AlgEquation -alg=eq -equation="x+y" -add=1
    SetHeight -z=0 -alg=eq
    ...
    AddDiscontinuityLine -x1=8000 -y1=0 -x2=-8000 -y2=4000 
    ...
    MakeTriangulation

![example](https://lh4.googleusercontent.com/-KDoVMo-udx0/UhodJwLCCOI/AAAAAAAAKvQ/Vc2v_uDX2Es/s700-no/discontinuity.jpg)