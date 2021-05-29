#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[CoarseningAlgorithms](CoarseningAlgorithms.md 'BoSSS.Foundation.Grid.Aggregation.CoarseningAlgorithms')
## CoarseningAlgorithms.Coarsen(IGrid, int) Method
coarsens level [ag](CoarseningAlgorithms_Coarsen_jbG6ucxkZGbLoP0QqkxiWQ.md#BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_Coarsen(BoSSS_Foundation_Grid_IGrid_int)_ag 'BoSSS.Foundation.Grid.Aggregation.CoarseningAlgorithms.Coarsen(BoSSS.Foundation.Grid.IGrid, int).ag') (aggregation of grid objects)  
```csharp
public static BoSSS.Foundation.Grid.Aggregation.AggregationGrid Coarsen(BoSSS.Foundation.Grid.IGrid ag, int AggCellCount);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_Coarsen(BoSSS_Foundation_Grid_IGrid_int)_ag'></a>
`ag` [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
input grid, which should be aggregated  
  
<a name='BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_Coarsen(BoSSS_Foundation_Grid_IGrid_int)_AggCellCount'></a>
`AggCellCount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
desired number of parts for each aggregate cell  
  
#### Returns
[AggregationGrid](AggregationGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid')  
