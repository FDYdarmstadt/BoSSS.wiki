#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver')
## DatabaseDriver.SaveGrid(IGrid, IDatabaseInfo) Method
Saves the given grid object to the database;  
```csharp
public System.Guid SaveGrid(BoSSS.Foundation.Grid.IGrid grid, BoSSS.Foundation.IO.IDatabaseInfo database);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseDriver_SaveGrid(BoSSS_Foundation_Grid_IGrid_BoSSS_Foundation_IO_IDatabaseInfo)_grid'></a>
`grid` [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
The grid to save.  
  
<a name='BoSSS_Foundation_IO_DatabaseDriver_SaveGrid(BoSSS_Foundation_Grid_IGrid_BoSSS_Foundation_IO_IDatabaseInfo)_database'></a>
`database` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
chaos  
  
#### Returns
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
the Guid of the [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')-object that was saved  
(equal to the [ID](IDatabaseEntityInfo_T__ID.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.ID')-property).  

Implements [SaveGrid(IGrid, IDatabaseInfo)](IDatabaseDriver_SaveGrid_+J6FZzCRzrJHVsw7gywTYQ.md 'BoSSS.Foundation.IO.IDatabaseDriver.SaveGrid(BoSSS.Foundation.Grid.IGrid, BoSSS.Foundation.IO.IDatabaseInfo)')  
