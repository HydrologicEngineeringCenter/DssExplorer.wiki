Welcome to the dotnet-dss-examples wiki!

This document is for .net programmers accessing HEC DSS files using the DSSIO and Hec.DSS assemblies.

The DSSReader and DSSWriter classes are designed to simplify reading and writing dss files using .net languages.  

DSS uses time military time stamps such as 2400 to represent the end of the day ‘midnight’.   A time of 2400 is not compatible with the .net DateTime object, and a time of 00:00 is not compatible with DSS.    The following table shows the DateTime conversions done by the DSSIO assembly when reading and writing.


DateTime conversions between .net and DSS

|.net DateTime	|DSS Date|
|--|--|
|01JAN2001 00:00|31DEC2000  2400 |
|02Jan1861 00:00|01Jan1861 24:00|
	
	


TimeSeries data

```csharp
string path = "/MISSISSIPPI/ST. LOUIS/FLOW//1Day/OBS/";
            using (DSSReader r = new DSSReader("sample7.dss"))
            {
                DateTime t1 = DateTime.Parse("1861-01-02");
                DateTime t2 = DateTime.Parse("1861-01-18");

                var s = r.GetTimeSeries(path, t1, t2);

                var loc = s.LocationInformation;

                Console.WriteLine(loc.CoordinateID);
                Console.WriteLine(loc.XOrdinate);
                Console.WriteLine(loc.YOrdinate);
                Console.WriteLine(loc.ZOrdiante);

                var dt = s.ToDataTable();
                
            }
            
```
