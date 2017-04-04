### Extract high/low tides
``` R
HL(level, time, period = 13, phantom = TRUE, tides = "all")
```

The `HL()` function takes a dataset of water levels and extracts just the high and low tides. By default it caters to semi-diurnal tides, but it can also accommodate diurnal tides.

**Arguments**

* `level` is a vector of water levels, recorded at regular intervals.

* `time` is a vector (numeric or POSIX) with the time of each water level measurement. Units must be minutes.

* `period` is an estimate of tidal period (the time for a full tidal cycle). Units must be hours. The default, 13 hours, is appropriate for semi-diurnal or mixed semi-diurnal systems. 

* `phantom` is a protective measure taken to avoid artificial high or low tide at the end of the dataset. If the water level measurements end precisely at a low or high tide, this can be changed to `FALSE`.

* `tides` is used to optionally subset the output to include only high or low tides. This argument can be `all` (default), `H`, or `L`

**Output**

A dataframe of tide levels, associated time stamps, and tide type (`H` or `L`).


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

# calculate mean sea level over the period
mhw <- mean(batt.HL$level[batt.HL$tide == "H"])
mlw <- mean(batt.HL$level[batt.HL$tide == "L"])
msl <- mhw - msl
msl
#[1] 1.428917 # mean sea level in m NAVD

# if you only want high tides
batt.H <- HL(level = data[, 2], time = data[, 1], tide = "H")
head(batt.H)
#   level                time tide
#1 -0.123 2015-01-01 10:00:00    H
#2 -0.189 2015-01-01 22:24:00    H
#3 -0.159 2015-01-02 11:30:00    H
#4 -0.291 2015-01-02 23:12:00    H
#5  0.093 2015-01-03 11:36:00    H
#6  0.125 2015-01-04 00:06:00    H
```

  
  
  
  
  
   
 
### Plot high and low tides
``` R
HL.plot(level, time, period = 13, phantom = TRUE, tides = "all")
```

**Arguments**

These are identical to `HL()`, described above


**Output**

A plot of water levels, with red and blue dots superimposed on high and low tides.


**Example**

``` R
HL.plot(level = data[, 2], time = data[, 1])
```

![plot?](https://raw.githubusercontent.com/troyhill/images/master/NYC_tides_2015.png "Extracted tides")