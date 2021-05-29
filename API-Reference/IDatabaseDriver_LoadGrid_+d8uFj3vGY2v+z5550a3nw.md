#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IDatabaseDriver](IDatabaseDriver.md 'BoSSS.Foundation.IO.IDatabaseDriver')
## IDatabaseDriver.LoadGrid(Guid, IDatabaseInfo) Method
loads the grid identified by [gridId](IDatabaseDriver_LoadGrid_+d8uFj3vGY2v+z5550a3nw.md#BoSSS_Foundation_IO_IDatabaseDriver_LoadGrid(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_gridId 'BoSSS.Foundation.IO.IDatabaseDriver.LoadGrid(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).gridId') from the  
given database.  
```csharp
BoSSS.Foundation.Grid.IGrid LoadGrid(System.Guid gridId, BoSSS.Foundation.IO.IDatabaseInfo database);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IDatabaseDriver_LoadGrid(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_gridId'></a>
`gridId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The unique identifier of the grid.
  
<a name='BoSSS_Foundation_IO_IDatabaseDriver_LoadGrid(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_database'></a>
`database` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
The database that is associated with the grid.  
  
#### Returns
[IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
The loaded grid  
