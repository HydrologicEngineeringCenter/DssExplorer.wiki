
The DSSReader has a two methods to get an inventory of the contents of a DSS file:


```cs
/// <summary>
/// Gives uncondensed path names of the DSS file.  For condensed pathnames (so every path name with equal everything but d part), use GetCondensedPathNamesOfDSSFile()
/// </summary>
/// <param name="sorted">If true will give you a pathnames sorted alphabetically.  Otherwise will be in arbitrary order.</param>
/// <returns></returns>
public DSSPathCollection GetPathNamesOfDSSFile(bool sorted = false);

/// <summary>
/// Gives condensed path names of the DSS File.  Condensed means that for every path name that has equal everything but D part, merge it into one path. 
/// Will always give the path names sorted.
/// </summary>
/// <param name="includeRecordType"includeRecordType>set to true to get record type</param>
/// <returns></returns>
public DSSPathCollection GetCondensedPathNames(bool includeRecordType=false);
```


