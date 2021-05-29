#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData')
## AggregationGridData.AggregationGridData(AggregationGrid, int[][]) Constructor
Constructor.  
```csharp
public AggregationGridData(BoSSS.Foundation.Grid.Aggregation.AggregationGrid aggregationGrid, int[][] AggregationCells);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData_AggregationGridData(BoSSS_Foundation_Grid_Aggregation_AggregationGrid_int____)_aggregationGrid'></a>
`aggregationGrid` [AggregationGrid](AggregationGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid')  
Aggregation grid.  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData_AggregationGridData(BoSSS_Foundation_Grid_Aggregation_AggregationGrid_int____)_AggregationCells'></a>
`AggregationCells` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Coarse cells which build up the fine cells.  
- 1st index: coarse (i.e. this) grid cell index  
- 2nd index: enumeration  
- content: local cell index into the parent grid pGrid.  
  
