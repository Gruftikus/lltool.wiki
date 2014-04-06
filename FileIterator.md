Iterates over files

## Options

### Boolean

* `-recursive`: deeps into sub-directories

### Values

* `-pattern`: filename pattern

## Global variables

* `_filename` [output]: the filename, including the directory

## Example

    FileIterator -directory="" -pattern="*.dds" {
        Echo -text=$_filename
        ImportMapFromDDS -filename=$_filename -even -name=test -replacemap
        ScaleMap -sizeX=16 -sizeY=16 -map=test 
        SetFlag -name=newname -value=$_filename -replace=".dds" -with=".bmp"
        MkDir -path=newname -hasfilename
        ExportMap -filename=$newname -map=test
    }