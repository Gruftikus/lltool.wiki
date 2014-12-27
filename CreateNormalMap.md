Creates a normal map of the source heightmap `-map`

## Options

### Boolean

* `-shadows`: creates a normal map with [faked shadows](http://oblivion.nexusmods.com/mods/41243).

### Values

* `-map` [optional]: the source map name.
* `-name` [optional]: the name of the normal map. If not defined, the name of the source map + `_normal` is used.
* `-boost` [optional, default is 1.0]: elongates the z-axis by a factor
* `-northboost` [optional, default is 1.0]: enhances the "north flip option" of the faked shadows
* `-resolution` [optional, default is 4]: step resolution (in map units) for the faked shadows
* `-range` [optional, default is 32]: range (in map units) for the finest resolution range for the faked shadows
* `-totalrange` [optional, default is 1024]: total range (in map units) for the scanning for the faked shadows