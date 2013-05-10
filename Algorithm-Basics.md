Algorithms are merged (chained) via the adding/multiplying their values. Via this means a user can create specific algorithms based on height, slopes, locations etc... The chain to which the algorithm is added is defined via the `-alg` value.

Chaining is done via the following equations. The behavior is as follows: first, the value v_i of a specific algorithm is added to the running value v_r, after this operation the multiplication is done:

v_(r+1) = (v_r + c_add * v_i) * c_multiply * v_r

where  c_add and  c_multiply are the constants defined by `-multiply` and `-add`, respectively.

## Common options for all algorithms

### Values

* `-map` [optional, default depends on algorithm]: the map, needed for algorithm which depends on maps
* `-alg` [optional, default=`_heightmap_alg`]: the name of the algorithm chain.
* `-multiply` [optional, default=0]
* `-add` [optional, default=0]

If neither `-multiply` or `-add` has been defined, `-multiply=1` is used.
