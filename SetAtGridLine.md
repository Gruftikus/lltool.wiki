Acts as a "wall remover" for cell-based LOD systems. Cell border lines are iteratively sub-divided
until the maximal height difference falls below a defined value (`-max`).

## Options

### Values

* `-x`, `-y`: grid distance
* `-max`: maximal height which is acceptable unless a new node point is set.
* `-zmin`: minimal height for node additions. The algorithm is switched off below `-zmin`.

## Global variables 

* `_mindistance`: minimal distance to the grid nodes.

## Related Commands

See also [SplitAtGrid](SplitAtGrid).

## Detailed Explanation

Let us assume that a grid has already been set. In this case, the 2 grid vertex points are connected via a mesh line:

![example](https://lh5.googleusercontent.com/-yp0ba79trXs/UY1PeT2qD1I/AAAAAAAAI9Y/Lerqpp8PRoQ/s921/wall_remover_1.jpg)

The SetAtGridLine seeks now along this line and looks for the maximal distance of the mesh line above the terrain. `_mindistance` is used as a keepout region (very important to avoid endless iteration). In this case a new vertex node is added, and the new sections are evaluated again:

![example](https://lh5.googleusercontent.com/-jqTD19TH8aE/UY1PjAoFqNI/AAAAAAAAI90/vBz4KYlwVxw/s921/wall_remover_2.jpg).

As it can be seen in this example, the left new section is already filled by the keepout distance. The right one still has some room left for a new node. Under the condition that the terrain is still below the mesh line (larger than `max`), the section is divided again:

![example](https://lh5.googleusercontent.com/-ncx_EBy-1Yc/UY1PphRlOhI/AAAAAAAAI-A/LQb2ACyDosw/s921/wall_remover_3.jpg).



