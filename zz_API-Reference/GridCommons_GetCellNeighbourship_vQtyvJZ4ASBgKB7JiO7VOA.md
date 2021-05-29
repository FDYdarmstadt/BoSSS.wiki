#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.GetCellNeighbourship(bool) Method
Computes the neighbor cells globally (i.e. over all MPI processors) for each local cell.  
```csharp
public System.Collections.Generic.IEnumerable<BoSSS.Foundation.Grid.Classic.GridCommons.Neighbour>[] GetCellNeighbourship(bool IncludeBcCells);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_GetCellNeighbourship(bool)_IncludeBcCells'></a>
`IncludeBcCells` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Neighbour](GridCommons_Neighbour.md 'BoSSS.Foundation.Grid.Classic.GridCommons.Neighbour')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
<param name="IncludeBcCells">
            If true, also the boundary condition cells (<see cref="F:BoSSS.Foundation.Grid.Classic.GridCommons.BcCells" />) will be included in the output array.
            </param>  
            Cell-wise neighborship information:  
            - index: local cell index <em>j</em>, i.e. correlates with [Cells](GridCommons_Cells.md 'BoSSS.Foundation.Grid.Classic.GridCommons.Cells'); if [IncludeBcCells](GridCommons_GetCellNeighbourship_vQtyvJZ4ASBgKB7JiO7VOA.md#BoSSS_Foundation_Grid_Classic_GridCommons_GetCellNeighbourship(bool)_IncludeBcCells 'BoSSS.Foundation.Grid.Classic.GridCommons.GetCellNeighbourship(bool).IncludeBcCells') is true,  
              the information for boundary cells is added after the information for cells.  
            - content: for the index <em>j</em> the set of neighbor cells. If the global index ([Neighbour_GlobalIndex](GridCommons_Neighbour_Neighbour_GlobalIndex.md 'BoSSS.Foundation.Grid.Classic.GridCommons.Neighbour.Neighbour_GlobalIndex'))  
              is greater or equal than the global number of cells ([NumberOfCells](GridCommons_NumberOfCells.md 'BoSSS.Foundation.Grid.Classic.GridCommons.NumberOfCells')) the neighbor is a boundary condition cell,  
              ([BcCells](GridCommons_BcCells.md 'BoSSS.Foundation.Grid.Classic.GridCommons.BcCells')).  
            
