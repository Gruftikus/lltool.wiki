Density based on the second order derivative (in x- and y-direction) of the map. The name of the derivatives are the name of the source map + `_dx2`, `_dy2` as defined in [MakeDerivatives](MakeDerivatives). 

For common option see the [basic algorithm page](Algorithm Basics). The default map name is `_heightmap_filtered`.

## Example

    CreateMap -widthx=2000 -widthy=2000 -x1=-10000.0 -y1=-10000.0 -x2=10000.0 -y2=10000.0 -zscale=1
    AlgEquation -alg=eq -equation="(3000-3000*sin((x/5+y/2)/1000))"
    SetHeight -z=-1000 -alg=eq
    ...
    AlgSecondOrder

![example](https://lh3.googleusercontent.com/-Wc_YuyZMBNE/UXOcfj_KImI/AAAAAAAAAcc/KstbjrPfJpw/s920/algsecond.jpg)