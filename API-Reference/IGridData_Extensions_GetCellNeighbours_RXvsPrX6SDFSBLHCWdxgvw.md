#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.GetCellNeighbours(IGridData, int, GetCellNeighbours_Mode, int[], int[]) Method
Finds all neighbor cells for a given cell.  
```csharp
public static void GetCellNeighbours(this BoSSS.Foundation.Grid.IGridData g, int jCell, BoSSS.Foundation.Grid.GetCellNeighbours_Mode mode, out int[] CellNeighBours, out int[] ConectingEntities);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetCellNeighbours(BoSSS_Foundation_Grid_IGridData_int_BoSSS_Foundation_Grid_GetCellNeighbours_Mode_int___int__)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
Grid object.  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetCellNeighbours(BoSSS_Foundation_Grid_IGridData_int_BoSSS_Foundation_Grid_GetCellNeighbours_Mode_int___int__)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
a local cell index in the range of locally updated cells  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetCellNeighbours(BoSSS_Foundation_Grid_IGridData_int_BoSSS_Foundation_Grid_GetCellNeighbours_Mode_int___int__)_mode'></a>
`mode` [GetCellNeighbours_Mode](GetCellNeighbours_Mode.md 'BoSSS.Foundation.Grid.GetCellNeighbours_Mode')  
Interpretation of neighborhood: sharing a whole edge vs.  
sharing at least one vertex.  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetCellNeighbours(BoSSS_Foundation_Grid_IGridData_int_BoSSS_Foundation_Grid_GetCellNeighbours_Mode_int___int__)_CellNeighBours'></a>
`CellNeighBours` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
a collection of neighbor cells (local indices);  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetCellNeighbours(BoSSS_Foundation_Grid_IGridData_int_BoSSS_Foundation_Grid_GetCellNeighbours_Mode_int___int__)_ConectingEntities'></a>
`ConectingEntities` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
a collection of all edges/all vertices of cell  
[jCell](IGridData_Extensions_GetCellNeighbours_RXvsPrX6SDFSBLHCWdxgvw.md#BoSSS_Foundation_Grid_IGridData_Extensions_GetCellNeighbours(BoSSS_Foundation_Grid_IGridData_int_BoSSS_Foundation_Grid_GetCellNeighbours_Mode_int___int__)_jCell 'BoSSS.Foundation.Grid.IGridData_Extensions.GetCellNeighbours(BoSSS.Foundation.Grid.IGridData, int, BoSSS.Foundation.Grid.GetCellNeighbours_Mode, int[], int[]).jCell')
  
