#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.GetCellNeighboursViaEdges(IGridData, int, bool) Method
Finds all neighbor cells for a given cell;   
```csharp
public static System.Tuple<int,int,int>[] GetCellNeighboursViaEdges(this BoSSS.Foundation.Grid.IGridData g, int jCell, bool OmmitPeriodic=false);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetCellNeighboursViaEdges(BoSSS_Foundation_Grid_IGridData_int_bool)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
Grid object.  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetCellNeighboursViaEdges(BoSSS_Foundation_Grid_IGridData_int_bool)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetCellNeighboursViaEdges(BoSSS_Foundation_Grid_IGridData_int_bool)_OmmitPeriodic'></a>
`OmmitPeriodic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, neighborship relations originating from periodic boundary conditions are ignored.  
  
#### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
- 1st entry: local cell index of neighbor cell   
- 2nd index: edge index of connecting edge   
- 3rd index: whether the other cell is the in-cell (0) or the out-cell (1) of the edge  
