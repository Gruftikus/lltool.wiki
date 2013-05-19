Splits all the triangles along a line from (`x1`, `y1`) to (`x2`, `y2`). 

## Options

### Values

* `-x1`, `-y1`: position of the first vertex (must have been defined before the triangulation).
* `-x2`, `-y2`: position of the second vertex (must have been defined before the triangulation).


## Related Commands

See also [SplitAt](SplitAt) and [SplitAtGrid](SplitAtGrid).

## Example

    SetGrid -x=1000  -y=1000
    ...
    SelectAll 
    MakeTriangulation
    ...
    SplitBetween -x1=1000 -y1=-5000 -x2=-7000 -y2=8000

![example](http://lh6.googleusercontent.com/-bPuWnAZdujU/UZiURky6fzI/AAAAAAAAKb0/zEgF4cLcdcs/s600-no/split_between.jpg)