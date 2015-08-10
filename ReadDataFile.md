Reads vertex points from a data file.

## Options

### Boolean

* `-keepdistancegrid`: skips vertex file which are too close to the cell grid (uses `_mindistancegrid`)

### Values

* `-map` [optional, default=`_heightmap`]: name of the map
* `-filename`: name of the data file.

## Data file format

Each line of the data file should contain the vertex coordinates in x,y, separated by spaces or tabs:

    x1 y1
    x2 y2

Comments (with ';' or '#') or section names ([...]) can be added in the data file. Sections are just for editorial reasons.

## Global variables 

* `_mindistancegrid`
