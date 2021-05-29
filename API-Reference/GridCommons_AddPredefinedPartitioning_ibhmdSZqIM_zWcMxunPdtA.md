#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.AddPredefinedPartitioning(string, int[]) Method
adds a predefined partitioning to the grid   
```csharp
public void AddPredefinedPartitioning(string id, int[] cellToRankMap);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_AddPredefinedPartitioning(string_int__)_id'></a>
`id` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The unique name of the partitioning  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_AddPredefinedPartitioning(string_int__)_cellToRankMap'></a>
`cellToRankMap` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
For each cell, the MPI rank which should own the cell;  
  
