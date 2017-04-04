
### Measure bias in flooding duration estimates

``` R
dur.bias(data, station = 8518750, 
         ref.period = c("20120101", "20121231"), 
         time = "GMT")
```

This diagnostic tool is explained and explored more extensively in this post:
https://wetlandsandr.wordpress.com/2014/09/14/measuring-bias-in-flooding-duration-estimates/


**Arguments**

* `data` is a water level dataset. This dataset ***must*** have a time stamp column named 'datetime' with the first ten digits following the format `YYYY-MM-DD`. Different separators are fine, but the placement and number of digits for year, month, and day are critical. Date range ***must*** be continuous, or the "estimated" curve won't be accurate (datasets with gaps won't work well).

* `station` is the name or number of NOAA station to be used for reference data. Ideally, use the station closest to where your water level data was collected. This is fed to `noaa()` so must be compatible with `noaa`'s station argument. `noaa.stations()` can be used to get a list of active stations.

* `ref.period` sets the time period to which your data will be compared. This time period is considered unbiased. NOAA tide data are downloaded for this period and used to define the reference flooding-elevation relationship. This reference relationship is used to evaluate accuracy of flooding duration estimates determined by water level deployment. Use of whole calendar years is recommended. dates must be entered in format YYYYMMDD, in the form 'c(start_date, end_date)'.

* `time` is the time zone in which to download reference data. GMT is default; the NOAA website does not have all data available in all time zones.

**Output**
(1) A summary of root mean square errors is printed, 
(2) a data frame of elevations, flooding duration estimates, and their associated bias estimates is saved as output, and 
(3) two plots are made, graphically showing the relationship between predicted and reference flooding duration curves.

**Example**

``` R
# get some Battery data
batt6.2013 <- noaa(begindate = 20130101, enddate = 20131231, 
                   station = "Battery", interval = "6 minute")
 
# png("NY_HLplot_2013.png", width = 300, height = 200, units = "mm", res = 300)
par(mar = c(1, 4, 0.3, 0.3))
par(fig = c(0, 0.6, 0.55, 1))
HL.plot(batt6.2013[, 2], batt6.2013[, 1])
x1 <- batt6.2013[substr(as.character(batt6.2013[, 1]), 6, 7) == "02", 1][1]
x2 <- batt6.2013[substr(as.character(batt6.2013[, 1]), 6, 7) == "02", 1][length(batt6.2013[substr(as.character(batt6.2013[, 1]), 6, 7) == "02", 1])]
poly.x <- c(x1, x1, x2, x2)
poly.y <- c(-2, 0.81, 0.81, -2)
polygon(x = poly.x, y = poly.y, density = 0, col = "black", lty = 2, lwd = 2)
text( batt6.2013[100, 1], 0.7, "A")
# dev.off()
 

# create a subset with February's data - this is comparable to deploying 
# a water level logger only during February
batt.sub <- batt6.2013[substr(as.character(batt6.2013[, 1]), 6, 7) == "02", ]
 

# png("NY_HLplot_feb.png", width = 200, height = 100, units = "mm", res = 300)
par(new = T)
par(fig = c(0, 0.6, 0, 0.55))
par(mar = c(4, 4, 0.3, 0.3))
HL.plot(batt.sub[, 2], batt.sub[, 1])
text( batt.sub[10, 1], 0.7, "B")
 
par(new = T)
par(fig = c(0.6, 1, 0, 1))
par(mar = c(4, 0.5, 0.3, 3.5))
plot(fld.dur(batt6.2013[, 2]) ~ batt6.2013[, 2], cex = 0.1, col = "black",
     ylim = c(0, 1), yaxt="n", xlim = c(-1.75, 0.75),
     ylab="", xlab = "elevation (m; MHW)")   
text(-0.5, 0.65, "Full year")
text(-0.75, 0.30, "February", col = "red")
text(0.71, 1.01, "C")
axis(4,  las = 1, at=seq(0,1,by=.2), labels=paste(100*seq(0,1,by=.2), "%"), cex = 0.7)
points(fld.dur(batt.sub[, 2]) ~ batt.sub[, 2], cex = 0.1, col = "red")
# dev.off()


# for dur.bias to work, the column with timestamps must be 
# called "datetime"
names(batt.sub)[1] <- "datetime"
dur.bias(data = batt.sub, station = "Battery",
         ref.period = c("20130101", "20131231")
         )
#Joining by: time (GMT)
#Joining by: time (GMT)
#[1] "dur_bias_output.png saved to C:/RDATA" # figure 2, below
#     Min.   1st Qu.    Median      Mean   3rd Qu.      Max. 
#-0.009588  0.000000  0.000000  0.015600  0.023480  0.080340 

```

![alt text][dur.bias.graphic1]
**Figure 1.** Water levels at the Battery, NYC, during all of 2013 (panel A), February 2013 (panel B; area outlined in panel A), and the flooding duration curves for both time periods (panel C). Panels A and B were produced using VulnToolkit::HL.plot. For emphasis, high tides are indicated with red dots and low tides with blue dots.


![alt text][dur.bias.graphic2]
**Figure 2.** Comparison of flooding durations in February 2013 (“estimated values”) with the year as a whole (“reference values”) is shown in left panel – this is the same data as in Fig. 2C. Right panel shows the bias associated with estimated flooding durations. This figure is the graphical output from dur.bias.

[dur.bias.graphic1]: https://raw.githubusercontent.com/troyhill/images/master/NY_HLplot_2013.png "Figure 1"

[dur.bias.graphic2]: https://raw.githubusercontent.com/troyhill/images/master/NYC_dur_bias_output.png "Figure 2"


