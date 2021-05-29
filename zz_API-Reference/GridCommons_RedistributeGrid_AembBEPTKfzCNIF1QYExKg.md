#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.RedistributeGrid(int[]) Method
redistributes this grid, i.e. sends cells to different processors  
```csharp
public void RedistributeGrid(int[] part);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_RedistributeGrid(int__)_part'></a>
`part` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
MPI processor rank for each cell; index: local cell index;  
  

Implements [RedistributeGrid(int[])](IGrid_RedistributeGrid_RCs6SAu3YJNN30qY6sUNEw.md 'BoSSS.Foundation.Grid.IGrid.RedistributeGrid(int[])')  
