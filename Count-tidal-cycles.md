
``` R
number.tides(data, datetime, hl)
```

`number.tides()` appends columns to a dataframe indicating tidal cycles, flood tides, and ebb tides.

**Arguments**
* `data` is the dataframe to modify (containing water levels, time stamps)

* `datetime` is the date/time column from the full dataset (used as `time` argument in call to `HL()`)

* `hl` is the output from a call to `HL(..., tides = "all")`

**Output**

The same dataframe in the `data` argument, with additional columns assigning a number to each tidal cycle, ebb tide, and flood tide.


**Example**

``` R
# download some high-frequency tide data
data <- noaa(station = "The Battery", 
             begindate = 20150101, enddate = 20150531, 
             interval = "6 minute", datum = "NAVD")

# extract high and low tides
batt.HL <- HL(level = data[, 2], time = data[, 1])
head(batt.HL)
#   level                time tide
#1 -1.431 2015-01-01 03:30:00    L
#2 -0.123 2015-01-01 10:00:00    H
#3 -1.547 2015-01-01 16:36:00    L
#4 -0.189 2015-01-01 22:24:00    H
#5 -1.679 2015-01-02 04:30:00    L
#6 -0.159 2015-01-02 11:30:00    H

# now add tide numbers to the 6-minute dataset
battData2 <- number.tides(data = data, datetime = data[, 1], 
                          hl = batt.HL)

tail(battData2)
#               time (GMT) verified water level at The Battery (meters rel. to NAVD)     station ht.ind lt.ind
#36225 2015-05-31 23:24:00                                                     0.725 The Battery      0      0
#36226 2015-05-31 23:30:00                                                     0.721 The Battery      0      0
#36227 2015-05-31 23:36:00                                                     0.723 The Battery      0      0
#36228 2015-05-31 23:42:00                                                     0.731 The Battery      0      0
#36229 2015-05-31 23:48:00                                                     0.725 The Battery      0      0
#36230 2015-05-31 23:54:00                                                     0.727 The Battery      0      0
#      tide.no ebb.fld fld.no ebb.no
#36225     292       0    292     NA
#36226     292       0    292     NA
#36227     292       0    292     NA
#36228     292       0    292     NA
#36229     292       0    292     NA
#36230     292       0    292     NA
```

The column counting flood tides, `fld.no`, is `NA` during ebb tides; the ebb tide counter (`ebb.no`) behaves similarly. From here you can do lots of other cool analysis, particularly if you have ancillary data (e.g., water quality, velocity/channel cross-sectional areas, meteorology).

