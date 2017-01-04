This class provides a generic function based on any equation. The class is based on the [MTParser](http://www.codeproject.com/Articles/7335/An-extensible-math-expression-parser-with-plug-ins) by Mathieu Jacques, a full reference of the available build-in functions is available via this page.

The input to any equation are the coordinates in (x,y), these coordinates can be used in any expression.

For common option see the [basic algorithm page](Algorithm Basics). 

## Options

### Boolean

* `-red`, `-blue`, `-green`: if used together with the map-option, only the selected colors are taken as the z-value

### Values

* `-equation`: the equation defined as a string.
* `-map`: if used, the value `z` is taken from the map at the (x,y)-position
* `-zmin`, `-zmax`: if used together with the map-option, the resulting value is restricted to these boundaries

## Examples

    AlgEquation -equation="(3000-3000*sin((x/5+y/2)/1000))"

![example](https://lh6.googleusercontent.com/-9hVycbikLo4/UXPJzH3mGbI/AAAAAAAAAc4/qjua9yeYyxo/s921/algequation.jpg)