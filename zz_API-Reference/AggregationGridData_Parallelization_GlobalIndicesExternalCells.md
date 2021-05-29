#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData').[Parallelization](AggregationGridData_Parallelization.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization')
## AggregationGridData.Parallelization.GlobalIndicesExternalCells Property
Global indices of external cells (local indices j in the range  
[CellData.NoOfLocalUpdatedCells](https://docs.microsoft.com/en-us/dotnet/api/CellData.NoOfLocalUpdatedCells 'CellData.NoOfLocalUpdatedCells') <= j <  
[CellData.NoOfCells](https://docs.microsoft.com/en-us/dotnet/api/CellData.NoOfCells 'CellData.NoOfCells')); Note that there is an index  
offset, so the entry at index 0 is the global index of cell at  
local index [CellData.NoOfLocalUpdatedCells](https://docs.microsoft.com/en-us/dotnet/api/CellData.NoOfLocalUpdatedCells 'CellData.NoOfLocalUpdatedCells');  
See also [GlobalIndicesExternalCells](AggregationGridData_Parallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.GlobalIndicesExternalCells');  
```csharp
public long[] GlobalIndicesExternalCells { get; set; }
```
#### Property Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [GlobalIndicesExternalCells](IParallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.IParallelization.GlobalIndicesExternalCells')  
