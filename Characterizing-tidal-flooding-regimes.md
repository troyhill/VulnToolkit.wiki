Several functions in `Vulntoolkit` describe tidal flooding regimes. 

___

###Flooding frequency

``` R
fld.frq(z, ht,  units = "percent") 
```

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

elevs$wave.dur  <- fld.frq(data[, 2], elevs$elevs)
plot(elevs, pch = 19, cex = 0.6, las = 1,
     ylab = "flooding frequency (% of tides)",
     xlab = "elevation")

```
![alt text][fld.frq]


___

###Cumulative flooding duration

``` R
fld.dur(z, level) 
```


___

###Duration of individual flooding events

``` R
dur.events(level, elevation, percentile = 0.5, 
  units = "1 observation")
```

___

###Flooding depths

``` R
fld.depth(level, elevation, percentile = 0.5)
```

___

###Exposure to low-level waves

``` R
wave.dur(level, elevation, buffer = 0.050)
``` 

`wave.dur()` calculates the proportion of time when the water surface is within a vertical range (defined by `buffer`) of your target elevation (`elevation`). The longer the water surface is near an elevation, the greater the exposure to low-level waves.


**Example**
``` R
wave.dur(data[, 2], MHW) # data and MHW are defined above

# show changes with elevation
elevs           <- data.frame(elevs = c(-1000:1500) / 10^3)
elevs$wave.dur  <- wave.dur(data[, 2], elevs$elevs)
plot(elevs)
```
![alt text][wave.dur]

[fld.frq]: https://raw.githubusercontent.com/troyhill/images/master/NYC_fldfrq_2015.png "fld.frq() results"
[wave.dur]: https://raw.githubusercontent.com/troyhill/images/master/NYC_waveDur_2015.png "wave.dur() results"

