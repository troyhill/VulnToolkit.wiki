Several functions in `Vulntoolkit` describe tidal flooding regimes. 

___

### Flooding frequency

``` R
fld.frq(z, ht,  units = "percent") 
```

**Arguments**

**Output**


**Example**

``` R
# get some data from NOAA
data <- noaa(station = "The Battery", 
             begindate = 20150101, enddate = 20150531, 
             interval = "6 minute", datum = "NAVD")

# extract high and low tides
batt.HL <- HL(level = data[, 2], time = data[, 1])

# find MHW for the period of interest
MHW <- mean(batt.HL$level[batt.HL$tide == "H"])




# show how flooding frequency changes with elevation
elevs     <- data.frame(elev = seq(from = 0, to = 1.5, by = 0.005))
elevs$frq <- fld.frq(z = elevs$elev, 
                     ht = batt.HL[batt.HL$tide == "H", "level"])

plot(elevs, pch = 19, cex = 0.6, las = 1,
     ylab = "flooding frequency (% of tides)",
     xlab = "elevation")

```
![alt text][fld.frq]


___

### Cumulative flooding duration

``` R
fld.dur(z, level) 
```


**Arguments**

**Output**


**Example**

``` R
# data and MHW are defined in first example
elevs     <- data.frame(elev = seq(from = -1.5, to = 1.5, by = 0.005))
elevs$dur <- fld.dur(z = elevs$elev, 
                     level = data[, 2])
plot(elevs)
```
![alt text][fld.dur]


___

### Duration of individual flooding events

``` R
dur.events(level, elevation, percentile = 0.5, 
  units = "1 observation")
```


**Arguments**

**Output**


**Example**

``` R
# data and MHW are defined in first example
elevs     <- data.frame(elev = seq(from = -1.5, to = 1.5, by = 0.005))
elevs$events <- dur.events(elevation = elevs$elev, 
                     level = data[, 2])
plot(I(log(elevs$events[!is.na(elevs$events)])) ~ 
     elevs$elev[!is.na(elevs$events)], 
     pch = 19, cex = 0.6, las = 1,
     ylab = "median flooding event (hours; log scale)",
     xlab = "elevation")
```
![alt text][dur.events]

___

###Flooding depths

``` R
fld.depth(level, elevation, percentile = 0.5)
```



**Arguments**

**Output**


**Example**

``` R
# data and MHW are defined in first example
elevs     <- data.frame(elev = seq(from = -1.5, to = 1.5, by = 0.005))
elevs$median.depth <- fld.depth(elevation = elevs$elev, 
                     level = data[, 2])
```
![alt text][fld.depth]

___

### Exposure to low-level waves

``` R
wave.dur(level, elevation, buffer = 0.050)
``` 

`wave.dur()` calculates the proportion of time when the water surface is within a vertical range (defined by `buffer`) of your target elevation (`elevation`). The longer the water surface is near an elevation, the greater the exposure to low-level waves.


**Arguments**

**Output**


**Example**
``` R
# data and MHW are defined  in first example
# show changes with elevation
elevs           <- data.frame(elevs = c(-1000:1500) / 10^3)
elevs$wave.dur  <- wave.dur(data[, 2], elevs$elevs)
plot(elevs)
```
![alt text][wave.dur]

[fld.frq]: https://raw.githubusercontent.com/troyhill/images/master/NYC_fldfrq_2015.png "fld.frq() results"
[fld.dur]: https://raw.githubusercontent.com/troyhill/images/master/NYC_flddur_2015.png "fld.dur() results"
[dur.events]: https://raw.githubusercontent.com/troyhill/images/master/NYC_durevents_2015.png "dur.events() results"
[fld.depth]: https://raw.githubusercontent.com/troyhill/images/master/NYC_flddepth_2015.png "fld.depth() results"
[wave.dur]: https://raw.githubusercontent.com/troyhill/images/master/NYC_waveDur_2015.png "wave.dur() results"

