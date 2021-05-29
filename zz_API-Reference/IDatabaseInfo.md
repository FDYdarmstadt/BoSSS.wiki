#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## IDatabaseInfo Interface
Relevant information of a database object  
```csharp
public interface IDatabaseInfo :
System.IEquatable<BoSSS.Foundation.IO.IDatabaseInfo>
```

Derived  
&#8627; [DatabaseInfo](DatabaseInfo.md 'BoSSS.Foundation.IO.DatabaseInfo')  
&#8627; [NullDatabaseInfo](NullDatabaseInfo.md 'BoSSS.Foundation.IO.NullDatabaseInfo')  

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')  

| Properties | |
| :--- | :--- |
| [AlternateDbPaths](IDatabaseInfo_AlternateDbPaths.md 'BoSSS.Foundation.IO.IDatabaseInfo.AlternateDbPaths') | Alternative paths to access the database, if [DbPath](https://docs.microsoft.com/en-us/dotnet/api/DbPath 'DbPath') is not present on a given machine.<br/>This allows to use the same control file or object on different machines, where the database is located in a different path.<br/>- 1st entry: path into the local file system<br/>- 2nd entry: optional machine name filter<br/> |
| [Controller](IDatabaseInfo_Controller.md 'BoSSS.Foundation.IO.IDatabaseInfo.Controller') | Provides functionality to copy/move/delete info objects stored in<br/>the database<br/> |
| [Grids](IDatabaseInfo_Grids.md 'BoSSS.Foundation.IO.IDatabaseInfo.Grids') | The grids of this database.<br/> |
| [Path](IDatabaseInfo_Path.md 'BoSSS.Foundation.IO.IDatabaseInfo.Path') | Full path to the base directory of the database.<br/> |
| [Projects](IDatabaseInfo_Projects.md 'BoSSS.Foundation.IO.IDatabaseInfo.Projects') | Sessions sorted according to projects, see [ProjectName](ISessionInfo_ProjectName.md 'BoSSS.Foundation.IO.ISessionInfo.ProjectName').<br/> |
| [Sessions](IDatabaseInfo_Sessions.md 'BoSSS.Foundation.IO.IDatabaseInfo.Sessions') | The sessions of this database.<br/> |

| Methods | |
| :--- | :--- |
| [PathMatch(string)](IDatabaseInfo_PathMatch_oDOs3a9H1OnVJ3qn51wX_Q.md 'BoSSS.Foundation.IO.IDatabaseInfo.PathMatch(string)') | detects if some other path actually also points to this database<br/> |
