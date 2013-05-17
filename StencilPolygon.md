Splits all triangles at the border of the polygon shape, and removes all remaining triangles inside the shape. This means the original shape (the defined polygon) is removed from the mesh.

* `-name` (optional): the shape which is going to split the mesh. If not used, all polygons are used.

## Example

    ReadPolygonDataFile -filename="bunny.dat" -scale_x=30 -scale_y=-30 -transx=-7000 -transy=7000
    ...
    SelectAll 
    MakeTriangulation
    ...
    StencilPolygon -name="Bunny"

![example](https://lh6.googleusercontent.com/-rq-I6DdfNpc/UZZpWfnlJuI/AAAAAAAAKbg/vt1D6RnXvbs/s600-no/bunny_stencil.jpg)