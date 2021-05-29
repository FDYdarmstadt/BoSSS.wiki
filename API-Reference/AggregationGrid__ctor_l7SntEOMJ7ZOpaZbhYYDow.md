#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGrid](AggregationGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid')
## AggregationGrid.AggregationGrid(IGrid, int[][], long[]) Constructor
Constructor.  
```csharp
public AggregationGrid(BoSSS.Foundation.Grid.IGrid pGrid, int[][] AggregationCells, long[] AggregationCellGids=null);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGrid_AggregationGrid(BoSSS_Foundation_Grid_IGrid_int_____long__)_pGrid'></a>
`pGrid` [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
Parent grid.  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGrid_AggregationGrid(BoSSS_Foundation_Grid_IGrid_int_____long__)_AggregationCells'></a>
`AggregationCells` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Coarse cells which build up the fine cells.  
- 1st index: coarse (i.e. this) grid cell index  
- 2nd index: enumeration  
- content: local cell index into the parent grid [pGrid](AggregationGrid__ctor_l7SntEOMJ7ZOpaZbhYYDow.md#BoSSS_Foundation_Grid_Aggregation_AggregationGrid_AggregationGrid(BoSSS_Foundation_Grid_IGrid_int_____long__)_pGrid 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.AggregationGrid(BoSSS.Foundation.Grid.IGrid, int[][], long[]).pGrid').  
  
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGrid_AggregationGrid(BoSSS_Foundation_Grid_IGrid_int_____long__)_AggregationCellGids'></a>
`AggregationCellGids` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
GlobalID's for each of the [AggregationCells](AggregationGrid__ctor_l7SntEOMJ7ZOpaZbhYYDow.md#BoSSS_Foundation_Grid_Aggregation_AggregationGrid_AggregationGrid(BoSSS_Foundation_Grid_IGrid_int_____long__)_AggregationCells 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.AggregationGrid(BoSSS.Foundation.Grid.IGrid, int[][], long[]).AggregationCells');    
Optional, can be null - in this case, GlobalID's are chosen automatically;  
If not null, length must be equal to 1st length of [AggregationCells](AggregationGrid__ctor_l7SntEOMJ7ZOpaZbhYYDow.md#BoSSS_Foundation_Grid_Aggregation_AggregationGrid_AggregationGrid(BoSSS_Foundation_Grid_IGrid_int_____long__)_AggregationCells 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.AggregationGrid(BoSSS.Foundation.Grid.IGrid, int[][], long[]).AggregationCells').  
  
