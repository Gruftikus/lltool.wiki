Splits all triangles at the border of the polygon shape.

* `-name` (optional): the shape which is going to split the mesh. If not used, all polygons are used.

## Example

    ReadPolygonDataFile -filename="bunny.dat" -scale_x=30 -scale_y=-30 -transx=-7000 -transy=7000
    ...
    SelectAll 
    MakeTriangulation
    ...
    SplitAtPolygonBorder -name="Bunny"

![example](http://lh5.googleusercontent.com/-WnafibPhF3U/UZZmJz7ym2I/AAAAAAAAKbI/VfPpZYKBaxs/s600-no/bunny_lines.jpg)

Do you see the bunny? If not, take a look [here](StencilPolygon)