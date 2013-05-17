Bunny shape taken from [here](Bunny.dat).

## Example

    ReadPolygonDataFile -filename="bunny.dat" -scale_x=5 -scale_y=-5 -transy=0
    ...
    SelectAll 
    MakeTriangulation
    ...
    StencilPolygon -name="Bunny"

![example](https://lh4.googleusercontent.com/-Oku8EfnLv1U/UZZdRJsKpFI/AAAAAAAAKag/TrOqfUW224w/w1158-h636-no/polygon_bunny.jpg)