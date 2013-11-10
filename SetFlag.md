Unselects, set or changes flags or global variables.

## Options

### Boolean

* `-hidden`: Do not write the flag to file.
* `-unselect`: Unselects (and deletes) the flag.

### Values

* `-name`: the name of the flag
* `-value` [optional]: the value of the flag. If not used, the flag is used in boolean mode only.
* `-replace` [optional]: Searches for a replacement string...
* `-with` [optional]: ...and replaces all occurences with this value

## `SetFlag` in iterator mode

If the value is surrounded by curly brackets, it is evaluated as a comma-separated array with single elements.:

* `-value={val1, val2, val3, ...}`

In this case, `SetFlag` works in an iterator mode. The following single command (or block) is executed for each element in the array list, and the flag is assigned for each of the element to the value. E.g.:

    SetFlag -name=flag -value={a,b,c} {
        Echo -text="Flag is now: $flag" 
    }
will result in:

    a
    b
    c