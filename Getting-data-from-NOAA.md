VulnToolkit has several functions that bring data from the [NOAA CO-OPS website](http://co-ops.nos.noaa.gov/stations.html?type=Water+Levels "NOAA CO-OPS main page") into R.

### Find active stations
``` R
noaa.stations(state = "all")
```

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
  units = "meters", datum = "MHW", interval = "HL", time = "GMT", 
  continuous = "TRUE")
```

**Arguments**

* `begindate` sets the first day of data to download. The format must be YYYYMMDD. If a beginning date isn't specified, the first complete day of data will be used.

* `enddate` sets the final day of data to download. The format must be YYYYMMDD. If left unspecified, the last complete day of data will be used.

* `station` is the station name or ID number, available on the CO-OPS website or by using `noaa.stations()`. `station` can be numeric (station ID) or a string corresponding to the station name. The default station is Bridgeport, CT.

* `units` can be 'feet' or 'meters'. Default is 'meters'.

* `datum` sets the vertical reference datum, which defaults to 'MHW'. Alternative datums are 'station', 'NAVD', 'MLLW', 'MLW', 'MSL', 'MTL', 'MHW', 'MHHW', or 'IGLD' (some datums are not available at some sites).

* `interval` sets the measurement interval. This can be 'HL' (default), '6 minute', or 'hourly'. For data on monthly and annual time scales, see [psmsl()](https://github.com/troyhill/VulnToolkit/wiki/Getting-data-from-the-Permanent-Service-for-Mean-Sea-Level)

* `time` can be 'LST', 'GMT', or 'LST/LDT'. Not all time zones are available for all data. GMT appears to have wider availability than LST, so that's the default.

* `continuous` determines whether a continuous time series is produced, with lengthy gaps (not included in NOAA's data) are filled in with NAs. **By default, this is TRUE.** This option only applies to data at evenly spaced intervals (i.e., it applies to 6 minute or hourly data, but not to high/low data).


**Examples**

``` R 
# generate a list of relevant stations
d <- noaa.stations(state = c("OR", "RI", "MA")) 

# download data using noaa.stations() result
highlow <- noaa(station = d[1,1], begindate = 20130101)  
```

### Get harmonic constituents
`harcon(station)` scrapes all harmonic constituent data for a given station. 

`form.no(station)` uses harmonic constituent data from the NOAA CO-OPS website to calculate tidal form numbers as the ratio of the sum of K1 and O1 diurnal harmonic constituent amplitudes to the sum of the M2 and S2 semidiurnal amplitudes.

**Arguments**

* `station` is a station ID number or a vector of ID numbers (station names can't be used here yet)

**Output**

* `harcon()` returns a dataframe of harmonic constituents and their associated phases, amplitudes, and speeds.
* `form.no()` returns a dataframe of station number(s) and the corresponding tidal form number(s). This quantifies how strongly semi-diurnal a site's tides are.


**Examples**


``` R
# retrieve harmonic constituents
bport.cons <- harcon(8467150) # Bridgeport, CT
bport.cons

# calculate form number 
a <- form.no() # Brideport, CT is the default station
stn.list <- c("8467150", "8461490", "9454240")
b <- form.no(stn.list)
b
```

### Get tidal datums
`noaa.datums(station = 8467150)` scrapes elevation datums from NOAA CO-OPS website


**Arguments**

* `station` is a station ID number


**Output**


`noaa.datums()` returns a dataframe of vertical datum names elevations in meters relative to the station datum for the 1983-2001 epoch. The output also contains a column of times associated with relevant datums (record maximum and minimums, lowest and highest astronomical tides).


**Examples**

``` R
bport.datums <- noaa.datums() # Bridgeport, CT
battery.datums <- noaa.datums(station = 8518750) # Battery, NYC
```