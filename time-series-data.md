
DSS supports both Regular and Irregular interval Time Series data.

Regular interval data must have a consistent time step.  A data set that has exactly one value per day is regular interval time series with an interval of 1 day.   In the DSS convention the E part would be '1Day' like in  '/MISSISSIPPI/ST. LOUIS/FLOW//1Day/OBS/' 



# How do I read TimeSeries data from a DSS file?

The example below shows how to read time series data (January 2 to January 18) in 1861 from the file sample7.dss.  The specific data being read is specified by the path '/MISSISSIPPI/ST. LOUIS/FLOW//1Day/OBS/' .  In this example the D part is empty for the purpose of querying. (there are two consecutive slashes).    Data is read using the DSSReader.GetTimeSeries method.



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

# How do I write Time Series data?




