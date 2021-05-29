#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData')
## AggregationGridData.AggregationGridData(IGridData, int[][]) Constructor
Constructor.  
```csharp
public AggregationGridData(BoSSS.Foundation.Grid.IGridData pGrid, int[][] AggregationCells);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData_AggregationGridData(BoSSS_Foundation_Grid_IGridData_int____)_pGrid'></a>
`pGrid` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
Parent grid.  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData_AggregationGridData(BoSSS_Foundation_Grid_IGridData_int____)_AggregationCells'></a>
`AggregationCells` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Coarse cells which build up the fine cells.  
- 1st index: coarse (i.e. this) grid cell index  
- 2nd index: enumeration  
- content: local cell index into the parent grid [pGrid](AggregationGridData__ctor_HHomTUZZFTMkiq2Tv+eINg.md#BoSSS_Foundation_Grid_Aggregation_AggregationGridData_AggregationGridData(BoSSS_Foundation_Grid_IGridData_int____)_pGrid 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.AggregationGridData(BoSSS.Foundation.Grid.IGridData, int[][]).pGrid').  
  
