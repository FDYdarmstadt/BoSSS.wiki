#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## DatabaseInfo Class
Standard implementation of a database info object.  
```csharp
public class DatabaseInfo :
BoSSS.Foundation.IO.IDatabaseInfo,
System.IEquatable<BoSSS.Foundation.IO.IDatabaseInfo>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; DatabaseInfo  

Implements [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')  

| Constructors | |
| :--- | :--- |
| [DatabaseInfo(string)](DatabaseInfo__ctor_Tr+6p871IJVPnY+fgqznBQ.md 'BoSSS.Foundation.IO.DatabaseInfo.DatabaseInfo(string)') | Stores the path<br/> |

| Properties | |
| :--- | :--- |
| [AlternateDbPaths](DatabaseInfo_AlternateDbPaths.md 'BoSSS.Foundation.IO.DatabaseInfo.AlternateDbPaths') | Alternative paths to access the database, if [DbPath](https://docs.microsoft.com/en-us/dotnet/api/DbPath 'DbPath') is not present on a given machine.<br/>This allows to use the same control file or object on different machines, where the database is located in a different path.<br/>- 1st entry: path into the local file system<br/>- 2nd entry: optional machine name filter<br/> |
| [Controller](DatabaseInfo_Controller.md 'BoSSS.Foundation.IO.DatabaseInfo.Controller') | Provides functionality to copy/move/delete info objects stored in<br/>the database<br/> |
| [Grids](DatabaseInfo_Grids.md 'BoSSS.Foundation.IO.DatabaseInfo.Grids') | The grids of this database.<br/> |
| [Path](DatabaseInfo_Path.md 'BoSSS.Foundation.IO.DatabaseInfo.Path') | Full path to the base directory of the database.<br/> |
| [Projects](DatabaseInfo_Projects.md 'BoSSS.Foundation.IO.DatabaseInfo.Projects') | Sessions sorted according to projects, see [ProjectName](ISessionInfo_ProjectName.md 'BoSSS.Foundation.IO.ISessionInfo.ProjectName').<br/> |
| [Sessions](DatabaseInfo_Sessions.md 'BoSSS.Foundation.IO.DatabaseInfo.Sessions') | The sessions of this database.<br/> |

| Methods | |
| :--- | :--- |
| [Close(IDatabaseInfo)](DatabaseInfo_Close_KrLBQTtosiZANAv5hgxqDQ.md 'BoSSS.Foundation.IO.DatabaseInfo.Close(BoSSS.Foundation.IO.IDatabaseInfo)') | One of the stupid hacks that we have to do due to the shitty convoluted design of the database.<br/> |
| [CreateOrOpen(string)](DatabaseInfo_CreateOrOpen_9y49c54nCJhHDOuObDUDkA.md 'BoSSS.Foundation.IO.DatabaseInfo.CreateOrOpen(string)') | Tries to open a database if [path](DatabaseInfo_CreateOrOpen_9y49c54nCJhHDOuObDUDkA.md#BoSSS_Foundation_IO_DatabaseInfo_CreateOrOpen(string)_path 'BoSSS.Foundation.IO.DatabaseInfo.CreateOrOpen(string).path') is existent;<br/>Otherwise, creates a new database and opens it.<br/> |
| [Equals(IDatabaseInfo)](DatabaseInfo_Equals_bxDAf8jIhON7NpPiQ9R+qg.md 'BoSSS.Foundation.IO.DatabaseInfo.Equals(BoSSS.Foundation.IO.IDatabaseInfo)') | Reference equality<br/> |
| [Equals(object)](DatabaseInfo_Equals_GKgyWkYYvi_nhnC7mUpnUg.md 'BoSSS.Foundation.IO.DatabaseInfo.Equals(object)') |  |
| [GetHashCode()](DatabaseInfo_GetHashCode().md 'BoSSS.Foundation.IO.DatabaseInfo.GetHashCode()') |  |
| [Open(string)](DatabaseInfo_Open_HoyWRANaOzhmVEdrIgU2qQ.md 'BoSSS.Foundation.IO.DatabaseInfo.Open(string)') | Opens an existing <br/> |
| [PathMatch(string)](DatabaseInfo_PathMatch_h9lv8UztfwSFlqIMcLO54w.md 'BoSSS.Foundation.IO.DatabaseInfo.PathMatch(string)') | detects if some other path actually also points to this database<br/> |
| [ToString()](DatabaseInfo_ToString().md 'BoSSS.Foundation.IO.DatabaseInfo.ToString()') | Returns a string representation of this database.<br/> |
