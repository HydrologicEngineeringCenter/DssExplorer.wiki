
## What is DSS?

The HEC Data Storage System (HEC-DSS), is a database system designed to efficiently store and retrieve scientific data that is characteristically sequential and is typically used in hydrologic modeling applications. It originated in 1978 in order for modeling programs to exchange time-series data.  The original version was written for programs using the Fortran and “C” programming languages.  Over time, it has migrated to include programming interfaces for C++, Visual Basic, Java, and .net languages.


## How do I use DSS paths?

DSS stores all data under a path like  '/MISSISSIPPI/ST. LOUIS/FLOW//1Day/OBS/'.   This path has a convention for the different parts between the slashes //.   The pattern is /A/B/C/D/E/F/.  

### Time Series Convention

|path part|Conventions|examples|
|--|--|--|
|A|Basin Name| Boise River|
|B|Location| Lucky Peak Reservoir|
|C|Parameter|Flow|
|D|Block Date| 01Jan2001|
|E|Interval| 1Second, 1Hour, 6Hour, 1Day, 1Month, 1Year, IR-Day, Ir-Month, Ir-Year, Ir-Decade, Ir-Century|
|F|Version|Observed, edited, v1 |


The example intervals starting with Ir- are for irregular interval time series.


## What about DSS Military time like 01JAN2001:2400?

Typically a .net programmer will use the DateTime struct, and let the library work out the details. DSS uses time military time stamps such as 2400 to represent the end of the day ‘midnight’.   A time of 2400 is not compatible with the .net DateTime object, and a time of 00:00 is not compatible with DSS.    The following table shows the DateTime conversions done by the DSSIO assembly when reading and writing.


DateTime conversions between .net and DSS

|.net DateTime	|DSS Date|
|--|--|
|01JAN2001 00:00|31DEC2000  2400 |
|02Jan1861 00:00|01Jan1861 24:00|
	
	
