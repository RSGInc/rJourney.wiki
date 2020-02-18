The three main inputs are the following:
  1. Synthesized population text file representing households
  2. Land-use text file containing estimates of population, employment, and other key variables at the zone level
  3. Zone-to-zone matrices (skims) in either text or [OMX format](https://github.com/osPlanning/omx) containing travel times, costs, and other origin-destination (O-D) variables for auto, bus, rail, and air modes

Model coefficients are also provided in a set of .F12 text files. These files are used to calibrate each model step and should not be modified unless new data calls for re-estimation of the models.

Text files are expected to be space-delimited and in the exact column-order specified in the following lists. Missing columns should be populated with zeroes rather than omitted since the program expects all columns to be present. OMX files must contain only float/double data types (they will be rounded to integers at read time) and not contain values greater than the unsigned 2-byte integer maximum of 65,534.

## Households
Household data is read in the following column order. Data types are all integers, with `1` for True and `0` for False.
1. Household ID: household identification number
2. HH tract: 2010 residence Census tract Federal Information Processing Standard (FIPS) code
3. NUMA ID: Residence zone number
4. Size: number of persons in the household
5. Workers: number of employed persons in the household
6. Non-workers: number of nonemployed adults (age 18+) in the household
7. Has kids: whether household has children. Currently overwritten by comparing number of adults (workers plus non-workers) to household size
8. Age of household head: in years
9. Household income: the previous year total gross income, in dollars
10. Expansion factor: number of households this particular household represents

## Land Use
Census tract-level population and employment data. All data types are read as floating points, with the exception of zone ID, zone tracts, and zone state which are all integers. Columns are expected to be in the following order.
1. Zone ID: NUMA ID number
2. Tracts: the number of Census tracts in the zone
3. Area: the land area in the zone (square miles)
4. Latitude: the latitude of the NUMA centroid (degrees)
5. Longitude: the longitude of the NUMA centroid (degrees)
6. Fips: the state FIPS code
7. Park area: the land area in public parks (square miles)
8. Households: the number of households in the zone
9. Students: the number of university students enrolled in the zone
10. Total employment: the total number of jobs in the zone
11. Agriculture employment: the number of agricultural jobs in the zone
12. Mining employment: the number of mining jobs in the zone
13. Construction employment: the number of construction jobs in the zone
14. Manufacturing employment: the number of manufacturing jobs in the zone
15. Wholesale employment: the number of wholesale trade jobs in the zone
16. Retail employment: the number of retail trade jobs in the zone
17. Transportation employment: the number of transportation services jobs in the zone
18. Information employment: the number of information services jobs in the zone
19. Finance employment: the number of financial services jobs in the zone
20. RE employment: the number of real estate service jobs in the zone
21. Professional employment: the number of professional services jobs in the zone
22. Managerial employment: the number of managerial jobs in the zone
23. Admin employment: the number of administrative jobs in the zone
24. Education employment: the number of education jobs in the zone
25. Medical employment: the number of medical service jobs in the zone
26. Entertainment employment: the number of entertainment services jobs in the zone
27. Accommodation employment: the number of accommodation services jobs in the zone
28. Other service employment: the number of other service category jobs in the zone
29. Public administration employment: the number of public administration jobs in the zone
30. State employment: the number of state government jobs in the zone
31. Federal employment: the number of Federal government jobs in the zone
32. Bus stations: the number of bus stations within 40 miles of the zone centroid
33. Rail stations: the number of rail stations within 50 miles of the zone centroid
34. Station distance: distance from the zone centroid to the nearest rail station (miles)
35. Airports: the number of airports within 100 miles of the zone centroid
36. Airport distance: distance from the zone centroid to the nearest airport (miles)

## Skims
Zone-to-zone matrices may be in either text (space-separated) or OMX format. Input values are read as [unsigned (non-negative) integers](https://wiki.freepascal.org/Word), with a maximum of 65,534 for all values.

For text skims, use three separate files for road, rail, and air. Like [households](https://github.com/RSGInc/rJourney/wiki/Input-Preparation#households) and [land use](https://github.com/RSGInc/rJourney/wiki/Input-Preparation#land-use), the files' columns are expected to be in precise order. OMX skims may either be combined in a single file, or kept in separate road, rail, and air files. Matrix row numbers correspond to the origin zone NUMA number, and matrix columns correspond to the destination zone NUMA number. rJourney expects table names to match exactly (table names are case-sensitive).

### Road
|**Text column position**|**OMX table name**|**Description**|
|------------------------|------------------|---------------|
| 1                      | [row index]      | NUMA ID of origin zone |
| 2                      | [col index]      | NUMA ID of destination zone |
| 3                      | `carTime`        | Travel time by car in minutes (0 indicates no road connection) |
| 4                      | `carDist`        | Distance by car in miles |
| 5                      | `carToll`        | Car toll cost in dollars |
| 6                      | `busTime`        | Travel time by bus in minutes |
| 7                      | `busFare`        | Bus fare cost in dollars |

### Rail
|**Text column position**|**OMX table name**|**Description**|
|------------------------|------------------|---------------|
| 1                      | [row index]      | NUMA ID of origin zone |
| 2                      | [col index]      | NUMA ID of destination zone |
| 3                      | `railTime`       | Travel time by rail in minutes, including stops |
| 4                      | `railXfer`       | Rail transfers times 100 |
| 5                      | `railFreq`       | Departures per week |
| 6                      | `railEconFare`   | Economy fare in dollars |
| 7                      | `railBusiFare`   | Business fare in dollars |
| 8                      | `railAcEgDist`   | Access/egress distance: miles from NUMA to station, maximum is 50 |
| 9                      | `railOrigStation`| ID number of origin station |
| 10                     | `railDestStation`| ID number of destination station |

#### Air
|**Text column position**|**OMX table name**|**Description**|
|------------------------|------------------|---------------|
| 1                      | [row index]      | NUMA ID of origin zone |
| 2                      | [col index]      | NUMA ID of destination zone |
| 3                      | `airTime`        | In-air flight time, 0 indicates no air connection |
| 4                      | `airXfer`        | Average airport pair transfers times 100 |
| 5                      | `airFreqDirect`  | Direct frequency: departures per week for direct flights between zones |
| 6                      | `airFreq1Stop`   | One-stop frequency: departures per week with one stop |
| 7                      | `airFreq2Stop`   | Two-stop frequency: departures per week with two stops |
| 8                      | `airReli30`      | On-time percentage: percentage of flights arriving within 30 minutes of scheduled time |
| 9                      | `airEconFare`    | Economy fare in dollars |
| 10                     | `airBusiFare`    | Business fare in dollars |
| 11                     | `airAcEgDist`    | Access/egress distance: miles from NUMA to airport |
| 12                     | `airOrigAirport` | ID number for origin airport |
| 13                     | `airDestAirport` | ID number for dest airport |