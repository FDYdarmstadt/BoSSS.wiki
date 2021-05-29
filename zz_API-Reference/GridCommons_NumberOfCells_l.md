#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.NumberOfCells_l Property
The total number of cells in all MPI processes.  
Required by [LoadGridData(IGrid)](DatabaseDriver_LoadGridData_xgb4uMAagAW00isPdPLYOA.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadGridData(BoSSS.Foundation.Grid.IGrid)') to distribute the cells   
over all given processors;  
```csharp
public long NumberOfCells_l { get; }
```
#### Property Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')
