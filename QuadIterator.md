Iterates over the quad tree which is assigned to the map `-map`

## Options

### Values

* `-map` [optional, default=`_heightmap`]: the map name.
* `-level` [optional, default=0]: use the selected level for iteration.

## Example

    SetFlag -name=level -value={0,1} {
        QuadIterator -level=$level {
            ExportMap -depth=32  -filename="$level.$_quad_x.$_quad_y.new.bmp" 
        }
    }