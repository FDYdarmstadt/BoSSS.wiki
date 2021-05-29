#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[GridDatabaseDriver](GridDatabaseDriver.md 'BoSSS.Foundation.IO.GridDatabaseDriver')
## GridDatabaseDriver.LoadGrid(Guid, IDatabaseInfo) Method
loads the grid identified by [uid](GridDatabaseDriver_LoadGrid__3AwpNqAHrRxAKR4fF9_jg.md#BoSSS_Foundation_IO_GridDatabaseDriver_LoadGrid(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_uid 'BoSSS.Foundation.IO.GridDatabaseDriver.LoadGrid(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).uid') from the  
given [database](GridDatabaseDriver_LoadGrid__3AwpNqAHrRxAKR4fF9_jg.md#BoSSS_Foundation_IO_GridDatabaseDriver_LoadGrid(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_database 'BoSSS.Foundation.IO.GridDatabaseDriver.LoadGrid(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).database')
```csharp
public BoSSS.Foundation.Grid.IGrid LoadGrid(System.Guid uid, BoSSS.Foundation.IO.IDatabaseInfo database);
```
#### Parameters
<a name='BoSSS_Foundation_IO_GridDatabaseDriver_LoadGrid(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_uid'></a>
`uid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The unique identifier of the grid.
  
<a name='BoSSS_Foundation_IO_GridDatabaseDriver_LoadGrid(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_database'></a>
`database` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
The database that is associated with the grid.  
  
#### Returns
[IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
The loaded grid  
