Like [CreatePolygon](CreatePolygon) and [AddVertexToPolygon](AddVertexToPolygon), ReadPolygonDataFile allows to create polygons and to add vertices. The polygon coordinates are stored in a data file (see [here](Bunny.dat) for an example), which have the following syntax:

    [name1]
    x1,y1
    x2,y2
    ...
    [name2]
    ...

where the names in the brackets are the names of the shapes defined by the following coordinates. The coordinates can also be separated by spaces:

    ...
    x2 y2
    ...

* `-filename`: the filename.
* `-name` (optional): the name of the shape to be read. If not defined, all shapes are read and added to the system.
* `-scaleX`, `-scaleY`: scaling of the shape
* `-transX`, `-transY`: transformation

N.b. first the scaling is applied, than the transformation.




