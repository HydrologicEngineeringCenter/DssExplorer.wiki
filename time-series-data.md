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