#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## IGrid Interface
Common interface for all grids  
```csharp
public interface IGrid :
BoSSS.Foundation.IO.IGridInfo,
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.IGridInfo>,
System.IEquatable<BoSSS.Foundation.IO.IGridInfo>
```

Derived  
&#8627; [AggregationGrid](AggregationGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid')  
&#8627; [GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')  

Implements [IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo'), [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')  

| Properties | |
| :--- | :--- |
| [CellPartitioning](IGrid_CellPartitioning.md 'BoSSS.Foundation.Grid.IGrid.CellPartitioning') | Gets the partition of cells over the MPI processes;<br/> |
| [GridSerializationHandler](IGrid_GridSerializationHandler.md 'BoSSS.Foundation.Grid.IGrid.GridSerializationHandler') | %<br/> |
| [iGridData](IGrid_iGridData.md 'BoSSS.Foundation.Grid.IGrid.iGridData') | Access to grid metrics<br/> |
| [MyRank](IGrid_MyRank.md 'BoSSS.Foundation.Grid.IGrid.MyRank') | MPI process rank (within world communicator)<br/> |
| [PeriodicTrafo](IGrid_PeriodicTrafo.md 'BoSSS.Foundation.Grid.IGrid.PeriodicTrafo') | list of transformations which describe how some edges should be transformed to other edges;<br/> |
| [Size](IGrid_Size.md 'BoSSS.Foundation.Grid.IGrid.Size') | MPI world communicator size <br/> |

| Methods | |
| :--- | :--- |
| [InvalidateGridData()](IGrid_InvalidateGridData().md 'BoSSS.Foundation.Grid.IGrid.InvalidateGridData()') | Releases the object cached in [iGridData](IGrid_iGridData.md 'BoSSS.Foundation.Grid.IGrid.iGridData'); this is necessary if <br/>the grid object was changed somehow.<br/> |
| [Redistribute(IDatabaseDriver, GridPartType, string)](IGrid_Redistribute_sWSUZligkxTcKAKjGQG3tQ.md 'BoSSS.Foundation.Grid.IGrid.Redistribute(BoSSS.Foundation.IO.IDatabaseDriver, BoSSS.Foundation.Grid.GridPartType, string)') | Driver method for grid redistribution; this includes <br/>- computing a new partition <br/>- application of the partition to this grid, i.e. invocation off [RedistributeGrid(int[])](IGrid_RedistributeGrid_RCs6SAu3YJNN30qY6sUNEw.md 'BoSSS.Foundation.Grid.IGrid.RedistributeGrid(int[])') |
| [RedistributeGrid(int[])](IGrid_RedistributeGrid_RCs6SAu3YJNN30qY6sUNEw.md 'BoSSS.Foundation.Grid.IGrid.RedistributeGrid(int[])') | redistributes this grid, i.e. sends cells to different processors<br/> |
