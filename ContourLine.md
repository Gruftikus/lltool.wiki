Sets vertex points at a specific height `z` with a defined granularity (`x`, `y`). This feature can be used to improve e.g. coast lines.

Basically, the algorithm scans the selected region grid point by grid point and put, whereever it crosses the selected height `z` a new vertex point. To place this new vertex point, 2 methods are available: a linear interpolation between the 2 grid points (with the option `-linear`), this is fast, but might be unprecise. The other method is to scan the area between the 2 grid points pixel by pixel.

## Options

### Boolean

* `-findmin`, `-findmax`: 
* `-setmin`, `-setmax`:
* `-linear`
* `-onlyintracell`:

### Values

* `-x`, `-y`:
* `-z`: 
* `-offsetx`, `-offsety`:

## Example

    ContourLine -x=100 -y=100 -z=1000 -offsetx=0 -offsety=0 

![example](https://lh5.googleusercontent.com/-O3Qst1Nbef0/UY9RThEqm8I/AAAAAAAAJks/uThdw8_Va_A/w1056-h558-no/contour.jpg)