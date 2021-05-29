#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[CoarseningAlgorithms](CoarseningAlgorithms.md 'BoSSS.Foundation.Grid.Aggregation.CoarseningAlgorithms')
## CoarseningAlgorithms.CreateSequence(IGrid, int) Method
Creates a sequence of aggregated grids, suitable for a multigrid algorithm  
```csharp
public static BoSSS.Foundation.Grid.Aggregation.AggregationGrid[] CreateSequence(BoSSS.Foundation.Grid.IGrid Grid, int MaxDepth=-1);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_CreateSequence(BoSSS_Foundation_Grid_IGrid_int)_Grid'></a>
`Grid` [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
original grid
  
<a name='BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_CreateSequence(BoSSS_Foundation_Grid_IGrid_int)_MaxDepth'></a>
`MaxDepth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
maximum number of refinements
  
#### Returns
[AggregationGrid](AggregationGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
