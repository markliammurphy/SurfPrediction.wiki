## About

Running this script as is will output three .csv files containing the wave, wind, and tide data for Wrightsville Beach, NC in 2016. 

## Functions

`read_NDBC_data` reads historic data from the NOAA's [National Data Buoy Center (NDBC)](https://www.ndbc.noaa.gov). To change buoy/data source, simply navigate to the [historical data page](https://www.ndbc.noaa.gov/download_data.php?filename=41010h2016.txt.gz&dir=data/historical/stdmet/) for the given buoy, copy the link to the .txt file, and paste it as a string in the function call.

`get_COOPS_data` generates a series of calls to the [NOAA Center for Operational Oceanographic Products and Services (CO-OPS) API](https://tidesandcurrents.noaa.gov/api/#requestResponse) and returns the results as a data frame. Since the 
CO-OPS API only allows access to 31 days of data at a time, the purpose of this function is to simplify the process of obtaining data over longer periods. To use, supply the desired start and end dates as strings. To get data from different stations or in different formats, time zones, etc. you can modify the "back_half" string. The hyperlink above provides more information.

## Tidying the data

### NDBC Data

#### Missing Values

In the historical buoy data from the NDBC, missing values are coded as 99, 999, or 9999 depending on the unit of the given metric. To remove columns that are entirely missing the function `is_useful` returns `True` if a column has either: A) more than one unique value, or B) a single unique value that is not in the set {99, 999, 9999} (i.e. year). Missing values in the remaining columns were replaced with `NA`.

#### Time Zones

NDBC historical data records time in UTC. To make it compatible with the WBLive data, the time zone was converted to EST.

#### Correcting Observation Times (Station 41110)

On August 31, 2016 observations at station 41110 started being taken at the 29th and 59th minute every hour, which doesn't match up with the wind data intervals. To account for this, the "date" for each of these observations is rounded up by one minute. There was a 5 day down period before this change occurred; no data exists for August 26, 2016 through August 30, 2016.

## Missing dates

In addition to the 5 missing days in the Station 41110 data, the data from Station jmpn7 is missing 3 days in their entirety. Each of these datasets are also missing a number of observations within 

## Combining the data

First the two NDBC data frames were merged using an inner join. Because Station 41110 only recorded every half-hour (whereas jmpn7 recorded every six minutes) the resulting data frame has a record for every half-hour. Next the CO-OPS tide data was tacked on using an inner join. Since the tide data was also recorded every six minutes, all observations inbetween the half-hour marks were lost. The final dataset includes swell, wind, and tide records for Wrightsville Beach at every half-hour mark of 2016 (excepting a few days when buoy(s) were down).

_Note: Station 41110 recorded at HH:06 and HH:36 - these are the half-hour marks in the final dataset_