A non-comprehensive list of possible runtime problems and their potential causes/solutions.

### ERangeError
Pascal has very limited memory capacities and therefore rJourney specifies upper limits on certain vector sizes to preserve space. Check the source code for hard-coded limits and check if your data exceeds them.
```
nTracts = [max number of census tracts that will fit in memory]
mZones =  [max number of zones that will fit in memory]
```

You might also see this error if your [input files](https://github.com/RSGInc/rJourney/wiki/Input-Preparation) contain more/fewer columns than expected.

### MatrixReadException
rJourney had a hard time with the input matrices. Make sure your input tables are named exactly as described [here](https://github.com/RSGInc/rJourney/wiki/Input-Preparation#omx) and that the square size of every table is equal to the maximum zone ID in your land-use file.