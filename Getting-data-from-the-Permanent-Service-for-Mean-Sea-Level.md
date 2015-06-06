Two functions in VulnToolkit interface with [PSMSL](http://www.psmsl.org "PSMSL main page") and bring their data into R.

### List available stations
``` R
psmsl.stations(type = "RLR", country = "all", sort.by = "country")
```

**Arguments**
* `type` refers to whether data is datum-controlled ("RLR"; the default) or not ("metric"). Metric data are reported exactly as received from the organization gathering the data and don't necessarily use the same datum between years. Revised local reference (“RLR”) data have undergone a quality control step that ensures they are all relative to a common datum, making them superior for analytical purposes. 

* `country` limits the countries shown in the output. This argument can be a string of up to 3 alphabetical characters. This flexibility was designed to help users who might not be sure of the relevant country code. So, inputting “U”, “US”, and “USA” generates increasingly narrow lists of stations. At present, this can only take one element, so something like country = c("USA", "ATA") won’t work. If you want to filter by multiple countries, you’re can download them independently and combine, or get the entire list and subset by whatever criteria you want.

* `sort.by` sorts the final dataframe. By default, output is sorted alphabetically by country code. Any column name can be used for sorting: ‘name’, ‘ID’, ‘lat’, ‘long’, ‘GLOSS_ID’, ‘country’, ‘date’, ‘coastline’, or ‘number’. ‘name’ and ‘date’ seem like the most useful alternative sorting criteria.


**Output**

A dataframe containing all Permanent Service for Mean Sea Level stations meeting `country` criterion, and sorted by the column specified in argument `sort.by`. Output has a row for each station, and columns showing each station's 'name', ‘ID’, ‘lat’, ‘long’, ‘GLOSS_ID’, ‘country’, ‘date’, ‘coastline’, and ‘number’. 


**Examples**

All of the arguments have defaults, so you could get a very long list of stations by simply typing: 
``` R
psmsl.stations()
```
See below for more usage.
  
  
  
  
  
   
 
### Access PSMSL data
``` R
psmsl(station = 12, type = "RLR", interval = "annual")
```

**Arguments**
* `station` sets the station(s) that you want data for; the default station is the Battery in NYC (station ID is 12). The `station` argument accepts station IDs (different from station numbers!) or station names, and a vector of multiple stations can mix the two classes. The main thing to be careful of is that station names need to be identical matches. 
* `type` was described above for `psmsl.stations()` 
* `interval` sets whether data are reported at "monthly" or "annual" time steps


**Output**

The output is a 5-column dataframe. Columns report 
  1. the year 
  2. mean sea level in mm
  3. an indicator of whether days are missing (or the number of days per month, if data is in monthly intervals)
  4. a quality flag (if it’s a 1, you should check the documentation for the site)
  5. the site name. 

If multiple stations are called at the same time, data is assembled in long form. 

PSMSL doesn't calculate monthly mean sea level if more than 15 days of data are missing. Similarly, annual mean sea level isn’t calculated if more than one month of data is missing. PSMSL uses “-99999″ as the sea level reading for periods that have more missing data than they permit. It’s a useful placeholder in some instances, but `psmsl()` replaces these -99999 values with NA. This makes it simple to analyze and plot the data right away.


**Examples**

``` R
a <- psmsl.stations(country = "USA", sort.by = "name")
 
# using the psmsl.stations call to define stations
data <- psmsl(station = a[c(42, 70), 1])
data
 
# call stations by name or ID
data.alt <- psmsl(station = c(12, "WILLETS POINT"), interval = "monthly")
 
head(data.alt)
#      year msl_mm days_missing flag                    site
#1 1856.042   6721            0    0 NEW YORK ( THE BATTERY)
#2 1856.125   6721            0    0 NEW YORK ( THE BATTERY)
#3 1856.208   6666            0    0 NEW YORK ( THE BATTERY)
#4 1856.292   6712            0    0 NEW YORK ( THE BATTERY)
#5 1856.375   6766            0    0 NEW YORK ( THE BATTERY)
#6 1856.458   6645            0    0 NEW YORK ( THE BATTERY)
 
tail(data.alt)
#         year msl_mm days_missing flag          site
#2722 2000.375   7185            0    0 WILLETS POINT
#2723 2000.458   7164            0    0 WILLETS POINT
#2724 2000.542   7219            0    0 WILLETS POINT
#2725 2000.625     NA            0    0 WILLETS POINT
#2726 2000.708     NA            0    0 WILLETS POINT
#2727 2000.792   7143            0    0 WILLETS POINT
```

From there, the data can be analyzed, plotted, etc.: 
	
``` R
library(ggplot2)
ggplot(data = data.alt, aes(x = year, y = msl_mm, colour = site)) +
  geom_line() + theme_bw() + scale_y_continuous("MSL (mm)")
```
![plot?](https://raw.githubusercontent.com/troyhill/images/master/psmsl_example_plot.png "ggplot example")
