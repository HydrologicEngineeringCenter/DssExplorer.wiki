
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
/// <param name="headerInfo">include Units, and Data type from the Header</param>
/// <param name="locationInfo">include </param>
/// <returns></returns>
public DSSPathCollection GetCondensedPathNames(bool includeRecordType = false, bool headerInfo = false, bool locationInfo = false)

```


Below is an image from the CatalogExplorer example program that displays the record type (using DSSPathcollection.ToDataTable() method)

![image](https://user-images.githubusercontent.com/4818531/65283881-ff304000-daec-11e9-8fec-fc7bd06effbc.png)



