#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[GridDatabaseDriver](GridDatabaseDriver.md 'BoSSS.Foundation.IO.GridDatabaseDriver')
## GridDatabaseDriver.SaveGridIfUnique(IGrid, bool, IDatabaseInfo) Method
Searches for an equivalent grid in the database and, if none is found  
saves a grid object to the database.  
```csharp
public System.Guid SaveGridIfUnique(ref BoSSS.Foundation.Grid.IGrid grid, out bool EquivalentGridFound, BoSSS.Foundation.IO.IDatabaseInfo database);
```
#### Parameters
<a name='BoSSS_Foundation_IO_GridDatabaseDriver_SaveGridIfUnique(BoSSS_Foundation_Grid_IGrid_bool_BoSSS_Foundation_IO_IDatabaseInfo)_grid'></a>
`grid` [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
On entry, the grid which should be saved to the database.  
On exit, either unchanged, or the equivalent grid.  
  
<a name='BoSSS_Foundation_IO_GridDatabaseDriver_SaveGridIfUnique(BoSSS_Foundation_Grid_IGrid_bool_BoSSS_Foundation_IO_IDatabaseInfo)_EquivalentGridFound'></a>
`EquivalentGridFound` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Indicates that an equivalent grid was found.  
  
<a name='BoSSS_Foundation_IO_GridDatabaseDriver_SaveGridIfUnique(BoSSS_Foundation_Grid_IGrid_bool_BoSSS_Foundation_IO_IDatabaseInfo)_database'></a>
`database` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
  
#### Returns
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
