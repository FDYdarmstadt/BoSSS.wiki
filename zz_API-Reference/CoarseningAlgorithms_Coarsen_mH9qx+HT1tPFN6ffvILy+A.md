#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[CoarseningAlgorithms](CoarseningAlgorithms.md 'BoSSS.Foundation.Grid.Aggregation.CoarseningAlgorithms')
## CoarseningAlgorithms.Coarsen(IGridData, int) Method
coarsens level [ag](CoarseningAlgorithms_Coarsen_mH9qx+HT1tPFN6ffvILy+A.md#BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_Coarsen(BoSSS_Foundation_Grid_IGridData_int)_ag 'BoSSS.Foundation.Grid.Aggregation.CoarseningAlgorithms.Coarsen(BoSSS.Foundation.Grid.IGridData, int).ag') (aggregation of grid data objects)  
```csharp
public static BoSSS.Foundation.Grid.Aggregation.AggregationGridData Coarsen(BoSSS.Foundation.Grid.IGridData ag, int AggCellCount);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_Coarsen(BoSSS_Foundation_Grid_IGridData_int)_ag'></a>
`ag` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
input grid, which should be aggregated  
  
<a name='BoSSS_Foundation_Grid_Aggregation_CoarseningAlgorithms_Coarsen(BoSSS_Foundation_Grid_IGridData_int)_AggCellCount'></a>
`AggCellCount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
desired number of parts for each aggregate cell  
  
#### Returns
[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData')  
