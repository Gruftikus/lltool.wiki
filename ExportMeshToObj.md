Exports the mesh of the `-map` to an obj file.

## Options

### Boolean

* `-createpedestals`: adds pedestal wall around the mesh border.
* `-flipu`, `-flipv`: flips the u,v coordinates
* `-sort`: sort triangles according to cells (first y-, then x- direction)

### Values

* `-filename`: name of the mesh file.
* `-mtlfilename`: name of the mtl file (to store the texture, _not for inherited commands_)
* `-texname`: filename of the texture.
* `-texmap`: name of the texture map (optional, but required if the texture coordinated differ from the current selection).
* `-transx`, `-transy`, `-transz`: makes the linear transformation of the world coordinate system.
* `-scale`: scales the mesh before exporting (scaling is done prior to transformation)
