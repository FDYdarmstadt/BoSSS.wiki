#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IParallelization](IParallelization.md 'BoSSS.Foundation.Grid.IParallelization')
## IParallelization.GlobalIndicesExternalCells Property
Global indices of external cells (local indices j in the range  
[NoOfLocalUpdatedCells](ILogicalCellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfLocalUpdatedCells') <= j <  
[Count](ILogicalCellData_Count.md 'BoSSS.Foundation.Grid.ILogicalCellData.Count')); Note that there is an index  
offset, so the entry at index 0 is the global index of cell at  
local index [NoOfLocalUpdatedCells](ILogicalCellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfLocalUpdatedCells');  
See also [GlobalIndicesExternalCells](IParallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.IParallelization.GlobalIndicesExternalCells');  
```csharp
long[] GlobalIndicesExternalCells { get; }
```
#### Property Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
