#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseInfo](DatabaseInfo.md 'BoSSS.Foundation.IO.DatabaseInfo')
## DatabaseInfo.AlternateDbPaths Property
Alternative paths to access the database, if [DbPath](https://docs.microsoft.com/en-us/dotnet/api/DbPath 'DbPath') is not present on a given machine.  
This allows to use the same control file or object on different machines, where the database is located in a different path.  
- 1st entry: path into the local file system  
- 2nd entry: optional machine name filter  
```csharp
public (string DbPath,string MachineFilter)[] AlternateDbPaths { get; }
```
#### Property Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [AlternateDbPaths](IDatabaseInfo_AlternateDbPaths.md 'BoSSS.Foundation.IO.IDatabaseInfo.AlternateDbPaths')  
