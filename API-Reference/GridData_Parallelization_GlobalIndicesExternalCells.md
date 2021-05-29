#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[Parallelization](GridData_Parallelization.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization')
## GridData.Parallelization.GlobalIndicesExternalCells Property
Global indices of external cells (local indices j in the range  
[NoOfLocalUpdatedCells](GridData_CellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.NoOfLocalUpdatedCells') <= j <  
[Count](GridData_CellData_Count.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.Count')); Note that there is an index  
offset, so the entry at index 0 is the global index of cell at  
local index [NoOfLocalUpdatedCells](GridData_CellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.NoOfLocalUpdatedCells');  
See also [GlobalIndicesExternalCells](GridData_Parallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.GlobalIndicesExternalCells');  
```csharp
public long[] GlobalIndicesExternalCells { get; set; }
```
#### Property Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [GlobalIndicesExternalCells](IParallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.IParallelization.GlobalIndicesExternalCells')  
