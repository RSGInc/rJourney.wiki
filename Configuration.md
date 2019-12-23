Once the [inputs](https://github.com/RSGInc/rJourney/wiki/Input-Preparation) are prepared, they can be specified in the config file along with other runtime options. See the [example config](https://github.com/RSGInc/rJourney/blob/master/rJourney_example_config.txt) for a complete list of options.

The prepared inputs are specified with the following lines:
```
InputDirectoryName            [input directory relative to the program directory]
RoadLOSFileName               [road skim file]
RailLOSFileName               [rail skim file]
AirLOSFileName                [air skim file]
ZoneLandUseFileName           [land use file]
HouseholdFileName             [households file]
```

The total number of households in the household input file must also be updated:
```
numberOfHouseholds            [length of households file]
```

The following options will subsample the input data:
```
MonthOfYear                   [1-12; 0 simulates all months]
EachDayOfTheMonth             [T or F; simulate each month separately]
RandomSeed                    [seed value for randomization]
Sample1inX                    [e.g. 5 would mean every fifth household is simulated]
SampleOffset                  [e.g. 3 would start at third household]
```

Batch mode allows the user to specify input files from the command line:
```
RunInBatchMode                [T or F]
```

And ouput settings may be set as well:
```
WriteHouseholdRecords         [T or F]
WriteTourRecords              [T or F]
OutputDirectoryName           outputs
HouseholdOutputFileName       [filename for household outputs]
TourOutputFileName            [filename for tour outputs]
AutoVehicleTripMatrixFileName [filename for trip matrix]
AutoPersonTripMatrixFileName  [filename for trip matrix]
BusPersonTripMatrixFileName   [filename for trip matrix]
RailPersonTripMatrixFileName  [filename for trip matrix]
AirPersonTripMatrixFileName   [filename for trip matrix]
```

Some scenarios can be configured/tested without needing to change any program code or input files. The percent-change settings allow the user to test the impact of changes to certain data categories. E.g. setting ScenarioPercentIncomeChange to 20 will increase all input incomes by 20%. Valid values range from -100 to any positive number.
```
AutoOperatingCentsPerMile     [fixed per mile driving cost, integer]
ScenarioPercentIncomeChange   [integer]
ScenarioPercentAutoCostChange [integer]
ScenarioPercentAutoTimeChange [integer]
ScenarioPercentAirFareChange  [integer]
ScenarioPercentRailTimeChange [integer]

```