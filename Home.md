[The batch syntax](wiki/Batch-Syntax)

# Commands

## Region selections

Some of the commands below (marked below with [selection]) work only on a defined part of the map.

* [`SelectAll`](wiki/SelectAll)
* [`SelectRec`](wiki/SelectRec)

## Map handling and administration

* [`CreateMap`](wiki/CreateMap)
* [`CreateNormalMap`](wiki/CreateNormalMap) [selection]
* [`ImportMap`](wiki/ImportMap)
* [`ImportMapFromDDS`](wiki/ImportMapFromDDS)
* [`ExportMap`](wiki/ExportMap) [selection]
* [`ExportMapToDDS`](wiki/ExportMapToDDS) [selection]
* [`CopyMap`](wiki/CopyMap) [selection]
* `MoveMap` [todo]
* `AddMap` [todo]
* `SubstractMap` [todo]
* [`DeleteMap`](wiki/DeleteMap)
* `MergeMap` [todo]

## Map manipulation

* [`SetHeight`](wiki/SetHeight) [selection]
* [`GetHeight`](wiki/GetHeight)
* [`FillColorMap`](wiki/FillColorMap) [entire map]
* [`Filter`](wiki/Filter) [entire map]
* [`MakeDerivatives`](wiki/MakeDerivatives) [entire map]
* [`DiamondSquare`](wiki/DiamondSquare)
* [`ScaleMap`](wiki/ScaleMap) [entire map]

## Vertex placement

* [`SetVertex`](wiki/SetVertex)
* [`ReadDataFile`](wiki/ReadDataFile)
* [`SetGrid`](wiki/SetGrid)
* [`SetGridBorder`](wiki/SetGridBorder)
* [`SetAtGridLine`](wiki/SetAtGridLine)
* [`ContourLine`](wiki/ContourLine)
* [`Panorama`](wiki/Panorama)
* [`SetAlgVertices`](wiki/SetAlgVertices): sets Monte-Carlo points based on algorithms
* `InactivateAllVertices`: diables all vertices in [selection]
* [`ActivateFractionOfVertices`](wiki/ActivateFractionOfVertices)
* `RemoveInactiveVertices`: removes the inactive vertices.

## Algorithms

Create algorithm chains:

* [`CreateAlgCollection`](wiki/CreateAlgCollection)

The common options (`-add`, `-multiply` and `-alg`) and the calculation of values of chained algorithms are explained on the [basic algorithm page](wiki/Algorithm Basics)

* [`AlgConst`](wiki/AlgConst)
* [`AlgLayer`](wiki/AlgLayer)
* [`AlgLinear`](wiki/AlgLinear)
* [`AlgRadial`](wiki/AlgRadial)
* [`AlgFirstOrder`](wiki/AlgFirstOrder)
* [`AlgSecondOrder`](wiki/AlgSecondOrder)
* [`AlgPeakFinder`](wiki/AlgPeakFinder)
* [`AlgEquation`](wiki/AlgEquation) [M$ version only]

See also the [comparison of different algorithms](wiki/Comparisons of algorithms).

## Iterators

* [`SetFlag`](wiki/SetFlag)
* [`QuadIterator`](wiki/QuadIterator) [makes a selection]
* [`CellIterator`](wiki/CellIterator) [works on selection, makes a new selection]
* [`FileIterator`](wiki/FileIterator)

## Triangulation

* `MakeTriangulation`: makes a Delaunay triangulation. Frezzes most of the vertex commands, and opens the possibility to modify and export the mesh.
* `RemoveTriangulation`: removes the triangulation.

## Mesh and triangle manipulation

* [`SplitAt`](wiki/SplitAt)
* [`SplitAtZ`](wiki/SplitAtZ) [selection]
* [`SplitBetween`](wiki/SplitBetween)
* [`SplitAtGrid`](wiki/SplitAtGrid)
* [`ActivateVisibleVertices`](wiki/ActivateVisibleVertices): re-activates only the visible vertices.
* `RemoveInactiveTriangles`: removes the triangles which have only deactivated vertices.
* [`SortTriangles`](wiki/SortTriangles)

## Discontinuities

* [`AddDiscontinuityLine`](wiki/AddDiscontinuityLine)
* [`AddDiscontinuityGrid`](wiki/AddDiscontinuityGrid)

## Polygon handling

Polygons are user-defined shapes embedded into the created mesh. They can be used to stencil out shapes. See [polygon page](wiki/Polygons) for details.

Done before the triangulation:

* [`CreatePolygon`](wiki/CreatePolygon)
* [`AddVertexToPolygon`](wiki/AddVertexToPolygon)
* [`ReadPolygonDataFile`](wiki/ReadPolygonDataFile)

Done after the triangulation:

* [`SplitAtPolygonBorder`](wiki/SplitAtPolygonBorder)
* [`StencilPolygon`](wiki/StencilPolygon)

## Mesh exports

* [`ExportMeshToObj`](wiki/ExportMeshToObj)
* [`ExportMeshToVRML`](wiki/ExportMeshToVRML)
* [`ExportMeshToPs`](wiki/ExportMeshToPs)

## Misc

* [`MkDir`](wiki/MkDir)
* [`CopyFile`](wiki/CopyFile)
* [`MatchRegEx`](wiki/MatchRegEx)

## Acknowledgements

### Software

[An extensible math expression parser with plug-ins (MTParser)](http://www.codeproject.com/Articles/7335/An-extensible-math-expression-parser-with-plug-ins) by Mathieu Jacques

[Triangle](http://www.cs.cmu.edu/~quake/triangle.html): "Engineering a 2D Quality Mesh Generator and Delaunay Triangulator", in "Applied Computational Geometry: Towards Geometric Engineering" (Ming C. Lin and Dinesh Manocha, editors), volume 1148 of Lecture Notes in Computer Science, pages 203-222, Springer-Verlag, Berlin, May 1996" by J. R. Shewchuk

[imageresampler](https://code.google.com/p/imageresampler/), a C++ class for separable filtering 2D image resampling by Rich Geldreich.

[crunch/crnlib](https://code.google.com/p/crunch/), for dds file generation.

### Tools

[Mesh Viewer](http://mview.sourceforge.net/) by Helmut Cantzler

### Literature

P. Pourke, "Triangulate: Efficient Triangulation Algorithm Suitable for Terrain Modelling", Presented at Pan Pacific Computer Conference, Beijing, China. January 1989, see link: http://paulbourke.net/papers/triangulate/

A. James Stewart, "Tunneling for Triangle Strips in Continuous "Level-of-Detail Meshes", Published in: Proceedings GRIN'01

M. B. Porcu, and R. Scateni, "An Iterative Stripification Algorithm Based on Dual Graph Operations", EUROGRAPHICS 2003

M. B. Porcu, N. Sanna and R. Scateni, "Efficiently keeping an optimal stripification over a CLOD mesh", The Journal of WSCG, Vol.13