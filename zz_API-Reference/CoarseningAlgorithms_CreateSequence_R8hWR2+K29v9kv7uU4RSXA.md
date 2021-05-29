#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[CoarseningAlgorithms](CoarseningAlgorithms.md 'BoSSS.Foundation.Grid.Aggregation.CoarseningAlgorithms')
## CoarseningAlgorithms.CreateSequence(IGridData, int) Method
Creates a sequence of aggregated grids, suitable for a multigrid algorithm  
```csharp
public static BoSSS.Foundation.Grid.Aggregation.AggregationGridData[] CreateSequence(BoSSS.Foundation.Grid.IGridData GridDat, int MaxDepth=-1);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_CreateSequence(BoSSS_Foundation_Grid_IGridData_int)_GridDat'></a>
`GridDat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
original grid
  
<a name='BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_CreateSequence(BoSSS_Foundation_Grid_IGridData_int)_MaxDepth'></a>
`MaxDepth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
maximum number of refinements
  
#### Returns
[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
