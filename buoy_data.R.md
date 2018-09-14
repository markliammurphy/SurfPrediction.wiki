## About

This script outputs three .csv files containing the wave, wind, and tide data for Wrightsville Beach, NC from 2008 through 2017. 

## Functions

`read_NDBC_data` reads historic data from the NOAA's [National Data Buoy Center (NDBC)](https://www.ndbc.noaa.gov). To change buoy/data source, simply navigate to the [historical data page](https://www.ndbc.noaa.gov/download_data.php?filename=41010h2016.txt.gz&dir=data/historical/stdmet/) for the given buoy, copy the link to the .txt file, and paste it as a string in the function call.

`get_COOPS_data` generates a series of calls to the [NOAA Center for Operational Oceanographic Products and Services (CO-OPS) API](https://tidesandcurrents.noaa.gov/api/#requestResponse) and returns the results as a data frame. Since the 
CO-OPS API only allows access to 31 days of data at a time, the purpose of this function is to simplify the process of obtaining data over longer periods. To use, supply the desired start and end dates as strings. To get data from different stations or in different formats, time zones, etc. you can modify the "back_half" string. The hyperlink above provides more information.

## Tidying the data

### NDBC Data

#### Missing Values

In the historical buoy data from the NDBC, missing values are coded as 99, 999, or 9999 depending on the unit of the given metric. To remove columns that are entirely missing the function `is_useful` returns `True` if a column has more than one unique value. To replace missing values within non-null columns the function `find_replace_na` replaces a value if it is equal to the column max **AND** is in the set {99, 999, 9999}.

While the raw historical data for stations 41110 and jmpn7 have the same columns, each dataset only has records for a subset of these columns (presumably because they are outfitted with different instruments). After dropping the null columns from each, the only variable the two datasets have in common is WTMP (water temperature).

#### Time Zones

NDBC historical data records time in UTC. To make it compatible with the WBLive data, the time zone was converted to EST.