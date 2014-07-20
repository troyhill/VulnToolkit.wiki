VulnToolkit has several functions that bring data from the [NOAA CO-OPS website](http://co-ops.nos.noaa.gov/stations.html?type=Water+Levels "NOAA CO-OPS main page") into R.

### Find active stations
`noaa.stations(state = "all")`

**Arguments**

* `state` offers an easy way of internally subsetting the data frame to the state(s) of interest. Default is to show 'all' stations.

**Output**
A dataframe with station names, states/territories, and station numbers. If a
vector of states is provided, some of which are invalid, a dataframe will be produced for the
valid states, with invalid locations noted.

**Examples**

``` R
a <- noaa.stations() # all active stations
b <- noaa.stations(state = "MA") # just MA
c <- noaa.stations(state = c("RI", "CT")) # multiple states
d <- noaa.stations(state = c("OR", "RI", "MA", "Germany", "Pluto")) 
```

### Get tide data
``` R
noaa(begindate = "begindate", enddate = "enddate", station = "8467150", 
units = "meters", datum = "MHW", interval = "HL", time = "GMT", continuous = "FALSE")
```

**Arguments**

* `begindate` sets the first day of data to download. The format must be YYYYMMDD. If a beginning date isn't specified, the first complete day of data will be used.

* `enddate` sets the final day of data to download. The format must be YYYYMMDD. If left unspecified, the last complete day of data will be used.

* `station` is the station name or ID number, available on the CO-OPS website or by using `noaa.stations()`. `station` can be numeric (station ID) or a string corresponding to the station name. The default station is Bridgeport, CT.

* `units` can be 'feet' or 'meters'. Default is 'meters'.

* `datum` sets the vertical reference datum, which defaults to 'MHW'. Alternative datums are 'station', 'NAVD', 'MLLW', 'MLW', 'MSL', 'MTL', 'MHW', 'MHHW', or 'IGLD' (some datums are not available at some sites).

* `interval` sets the measurement interval. This can be 'HL' (default), '6 minute', or 'hourly'. For data on monthly and annual time scales, see [psmsl()](https://github.com/troyhill/VulnToolkit/wiki/Getting-data-from-the-Permanent-Service-for-Mean-Sea-Level)

* `time` can be 'LST', 'GMT', or 'LST/LDT'. Not all time zones are available for all data. GMT appears to have wider availability than LST, so that's the default.

* `continuous` determines whether a continuous time series is produced, with lengthy gaps (not included in NOAA's data) are filled in with NAs. **By default, this is FALSE.** This option only applies to data at evenly spaced intervals (i.e., it applies to 6 minute or hourly data, but not to high/low data).


**Examples**
``` R 
# generate a list of relevant stations
d <- noaa.stations(state = c("OR", "RI", "MA")) 

# download data using noaa.stations() result
highlow <- noaa(station = d[1,1], begindate = 20130101)  
```

### Get harmonic constituents
`harcon()`

`form.no()`


### Get tidal datums
`noaa.datums()`


