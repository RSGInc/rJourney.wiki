The three main inputs are the following:
  - Synthesized population text file representing households
  - Land-use text file containing estimates of population, employment, and other key variables at the zone level
  - Zone-to-zone matrices (skims) in either text or [OMX format](https://github.com/osPlanning/omx) containing travel times, costs, and other origin-destination (O-D) variables for auto, bus, rail, and air modes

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

### Text
Use three separate files for road, rail, and air. The files' columns are expected to be in the following order:

#### Road
1. Origin: NUMA ID of origin zone
2. Destination: NUMA ID of destination zone
3. Car time: travel time by car in minutes (0 indicates no road connection)
4. Car distance: distance in miles
5. Car toll: in cents
6. Bus time: travel time by bus in minutes
7. Bus far: in dollars

#### Rail
1. Origin: NUMA ID of origin zone
2. Destination: NUMA ID of destination zone
3. Rail time: travel time by rail in minutes, including stops
4. Rail transfers: trail transfers times 100
5. Rail frequency: departures per week
6. Rail economy fare: economy fare in dollars
7. Rail business fare: business fare in dollars
8. Access/egress distance: miles from NUMA to station, maximum is 50
9. Origin station ID: ID number of origin station
10. Destination station ID: ID number of dest station

#### Air
1. Origin: NUMA ID of origin zone
2. Destination: NUMA ID of destination zone
3. Time: in-air flight time, 0 indicates no air connection
4. Air transfers: average airport pair transfers times 100
5. Direct frequency: departures per week for direct flights between zones
6. One-stop frequency: departures per week with one stop
7. Two-stop frequency: departures per week with two stops
8. On-time percentage: percentage of flights arriving within 30 minutes of scheduled time
9. Economy fare: in dollars
10. Business fare: in dollars
11. Access/egress distance: miles from NUMA to airport
12. Origin ID: ID number for origin airport
13. Destination ID: ID number for dest airport

### OMX

OMX skims may either be combined in a single file, or kept in separate road, rail, and air files. Matrix row numbers correspond to the origin zone NUMA number, and matrix columns correspond to the destination zone NUMA number. rJourney expects the following table names corresponding to the above columns (table names are case-sensitive).

#### Road
  - `carTime`
  - `carDist`
  - `carToll`
  - `busTime`
  - `busFare`

#### Rail
  - `railTime`
  - `railXfer`
  - `railFreq`
  - `railEconFare`
  - `railBusiFare`
  - `railAcEgDist`
  - `railOrigStation`
  - `railDestStation`

#### Air
  - `airTime`
  - `airXfer`
  - `airFreqDirect`
  - `airFreq1Stop`
  - `airFreq2Stop`
  - `airReli30`
  - `airEconFare`
  - `airBusiFare`
  - `airAcEgDist`
  - `airOrigAirport`
  - `airDestAirport`