#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController')
## DatabaseController.GetGridFiles(Guid, IDatabaseInfo) Method
Retrieves all files associated with a grid.  
```csharp
private System.Collections.Generic.IEnumerable<string> GetGridFiles(System.Guid gridID, BoSSS.Foundation.IO.IDatabaseInfo database);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseController_GetGridFiles(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_gridID'></a>
`gridID` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The grid ID
  
<a name='BoSSS_Foundation_IO_DatabaseController_GetGridFiles(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_database'></a>
`database` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
The database where the grid is located
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
Paths to all files associated with the grid
