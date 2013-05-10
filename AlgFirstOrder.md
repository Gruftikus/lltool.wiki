Density based on the first order derivative (in x- and y-direction) of the map. The name of the derivatives are the name of the source map + `_dx1`, `_dy1` as defined in [MakeDerivatives](MakeDerivatives). 

For common option see the [basic algorithm page](Algorithm Basics). The default map name is `_heightmap_filtered`.


## Example

    CreateMap -widthx=2000 -widthy=2000 -x1=-10000.0 -y1=-10000.0 -x2=10000.0 -y2=10000.0 -zscale=1
    AlgEquation -alg=eq -equation="(3000-3000*sin((x/5+y/2)/1000))"
    SetHeight -z=-1000 -alg=eq
    ...
    AlgFirstOrder

![example](https://lh5.googleusercontent.com/-SdkbqJZJNxs/UXOcfdp4uCI/AAAAAAAAAcc/aIeFXzE558E/s921/algfirst.jpg)