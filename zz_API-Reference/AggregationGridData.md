#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation')
## AggregationGridData Class
```csharp
public class AggregationGridData :
BoSSS.Foundation.Grid.IGridData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AggregationGridData  

Implements [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  

| Constructors | |
| :--- | :--- |
| [AggregationGridData(AggregationGrid, int[][])](AggregationGridData__ctor_vCLHLBBu_mw_rPqGPJEJ4w.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.AggregationGridData(BoSSS.Foundation.Grid.Aggregation.AggregationGrid, int[][])') | Constructor.<br/> |
| [AggregationGridData(IGridData, int[][])](AggregationGridData__ctor_HHomTUZZFTMkiq2Tv+eINg.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.AggregationGridData(BoSSS.Foundation.Grid.IGridData, int[][])') | Constructor.<br/> |

| Fields | |
| :--- | :--- |
| [m_Parallel](AggregationGridData_m_Parallel.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.m_Parallel') | see [Parallelization](AggregationGridData_Parallelization.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization') |

| Properties | |
| :--- | :--- |
| [AncestorGrid](AggregationGridData_AncestorGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.AncestorGrid') | The ancestor grid, from which the aggregation sequence was derived.<br/> |
| [CellPartitioning](AggregationGridData_CellPartitioning.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.CellPartitioning') | Gets the partitioning of cells over the MPI processes.<br/> |
| [CurrentGlobalIdPermutation](AggregationGridData_CurrentGlobalIdPermutation.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.CurrentGlobalIdPermutation') | The global ID for each cell<br/> |
| [Grid](AggregationGridData_Grid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Grid') | The grid for which information is provided<br/> |
| [GridID](AggregationGridData_GridID.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.GridID') | Identification of the grid in the BoSSS database, <br/>equal to the [ID](IDatabaseEntityInfo_T__ID.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.ID').<br/> |
| [iParallel](AggregationGridData_iParallel.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.iParallel') | see [Parallelization](AggregationGridData_Parallelization.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization') |
| [jCellCoarse2jCellFine](AggregationGridData_jCellCoarse2jCellFine.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.jCellCoarse2jCellFine') | Mapping from parent grid cell index to cell index within this aggregation grid.<br/>- index: local cell index within this aggregation grid.<br/>- content: local cell index within the parent grid ([ParentGrid](AggregationGridData_ParentGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.ParentGrid'))<br/> |
| [jCellFine2jCellCoarse](AggregationGridData_jCellFine2jCellCoarse.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.jCellFine2jCellCoarse') | Mapping from parent grid cell index to cell index within this aggregation grid.<br/>- index: local cell index within the parent grid ([ParentGrid](AggregationGridData_ParentGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.ParentGrid'))<br/>- content: local cell index within this aggregation grid.<br/> |
| [MgLevel](AggregationGridData_MgLevel.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.MgLevel') | Multi-grid level index.<br/> |
| [MpiRank](AggregationGridData_MpiRank.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.MpiRank') | MPI process rank (within world communicator)<br/> |
| [MpiSize](AggregationGridData_MpiSize.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.MpiSize') | MPI world communicator size <br/> |
| [ParentGrid](AggregationGridData_ParentGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.ParentGrid') | The grid from which this was coarsened.<br/> |
| [SpatialDimension](AggregationGridData_SpatialDimension.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.SpatialDimension') | The spatial dimension, induced from the parent grid ([ParentGrid](AggregationGridData_ParentGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.ParentGrid')).<br/> |

| Methods | |
| :--- | :--- |
| [DefineCellParts()](AggregationGridData_DefineCellParts().md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.DefineCellParts()') | Sets up the decomposition of the aggregate cell into elementary parts, which can be mapped to reference elements.<br/> |
| [Invalidate()](AggregationGridData_Invalidate().md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Invalidate()') | Clears (lots of) internal references for this object, to make sure that any attempt to use it leads to an exception.<br/> |
