#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## ILogicalCellData Interface
Properties of logical cell; A logical cell can be described as:  
- A logical cell may be composed of one or more geometrical parts.  
- there is always a single set of DG modes for one logical cell.  
- for typical meshes (no aggregation) the relation between logical and geometrical cells is 1:1  
```csharp
public interface ILogicalCellData
```

Derived  
&#8627; [LogicalCellData](AggregationGridData_LogicalCellData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.LogicalCellData')  
&#8627; [CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')  

| Properties | |
| :--- | :--- |
| [AggregateCellToParts](ILogicalCellData_AggregateCellToParts.md 'BoSSS.Foundation.Grid.ILogicalCellData.AggregateCellToParts') | Mapping from logical cells to geometrical cells; only required if geometrical and logical cells are not identical, *otherwise null*.<br/>- 1st index: local (logical) cell index<br/>- 2nd index: enumeration of geometrical cells (parts)<br/> |
| [CellNeighbours](ILogicalCellData_CellNeighbours.md 'BoSSS.Foundation.Grid.ILogicalCellData.CellNeighbours') | local indices of neighbor cells;<br/> - 1st index: local cell index;<br/> - 2nd index: enumeration<br/> |
| [Cells2Edges](ILogicalCellData_Cells2Edges.md 'BoSSS.Foundation.Grid.ILogicalCellData.Cells2Edges') | Which edges (see [CellIndices](ILogicalEdgeData_CellIndices.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.CellIndices')) bound to which cells? <br/>- 1st index: local cell index , only local updated<br/>- 2nd index: collection, order is arbitrary; <br/>- content : If  is positive, then cell  is the first<br/>  (IN) cell of edge . Otherwise, if  is<br/>  negative, then cell  is the second (OUT) cell of edge .<br/> |
| [Count](ILogicalCellData_Count.md 'BoSSS.Foundation.Grid.ILogicalCellData.Count') | [NoOfExternalCells](ILogicalCellData_NoOfExternalCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfExternalCells') plus [NoOfLocalUpdatedCells](ILogicalCellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfLocalUpdatedCells');<br/>             |
| [NoOfExternalCells](ILogicalCellData_NoOfExternalCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfExternalCells') | Number of locally stored external cells - no computations are carried out for<br/>that cells, but their values are needed.<br/> |
| [NoOfLocalUpdatedCells](ILogicalCellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfLocalUpdatedCells') | Number of locally updated cells - the cells which are computed on<br/>this processor (in contrast, see [NoOfExternalCells](ILogicalCellData_NoOfExternalCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfExternalCells'));<br/> |

| Methods | |
| :--- | :--- |
| [GetCellBoundingBox(int, BoundingBox)](ILogicalCellData_GetCellBoundingBox_PKG0Mq8fx5r8q6yhMY9AWA.md 'BoSSS.Foundation.Grid.ILogicalCellData.GetCellBoundingBox(int, BoSSS.Platform.Utils.Geom.BoundingBox)') | Computes the bounding box of cell [j](ILogicalCellData_GetCellBoundingBox_PKG0Mq8fx5r8q6yhMY9AWA.md#BoSSS_Foundation_Grid_ILogicalCellData_GetCellBoundingBox(int_BoSSS_Platform_Utils_Geom_BoundingBox)_j 'BoSSS.Foundation.Grid.ILogicalCellData.GetCellBoundingBox(int, BoSSS.Platform.Utils.Geom.BoundingBox).j').<br/> |
| [GetCellVolume(int)](ILogicalCellData_GetCellVolume_AT5+lTZNMexz+QglLFlWkg.md 'BoSSS.Foundation.Grid.ILogicalCellData.GetCellVolume(int)') | Returns the volume (to be more exact: the<br/>[SpatialDimension](IGridData_SpatialDimension.md 'BoSSS.Foundation.Grid.IGridData.SpatialDimension') - dimensional measure) of the<br/>cell [j](ILogicalCellData_GetCellVolume_AT5+lTZNMexz+QglLFlWkg.md#BoSSS_Foundation_Grid_ILogicalCellData_GetCellVolume(int)_j 'BoSSS.Foundation.Grid.ILogicalCellData.GetCellVolume(int).j');<br/> |
| [GetCenter(int)](ILogicalCellData_GetCenter_JuXhwYLiNxEgKOW2z2+96w.md 'BoSSS.Foundation.Grid.ILogicalCellData.GetCenter(int)') | Center-of-gravity for the cell<br/> |
| [GetGlobalID(int)](ILogicalCellData_GetGlobalID_nagQzt05vE5uaCViDLIOCQ.md 'BoSSS.Foundation.Grid.ILogicalCellData.GetGlobalID(int)') | Global identification (a cell index which remains constant under re-partitioning) for the [j](ILogicalCellData_GetGlobalID_nagQzt05vE5uaCViDLIOCQ.md#BoSSS_Foundation_Grid_ILogicalCellData_GetGlobalID(int)_j 'BoSSS.Foundation.Grid.ILogicalCellData.GetGlobalID(int).j')-th cell.<br/> |
| [GetInterpolationDegree(int)](ILogicalCellData_GetInterpolationDegree_wS8VUSy12DoWzrFdAk9Tmw.md 'BoSSS.Foundation.Grid.ILogicalCellData.GetInterpolationDegree(int)') | polynomial interpolation degree of the Reference-to-Global coordinate transformation (maximum over all geometrical parts).<br/> |
| [IsCellAffineLinear(int)](ILogicalCellData_IsCellAffineLinear_MGfNeBJHeVvo6YMRczASNA.md 'BoSSS.Foundation.Grid.ILogicalCellData.IsCellAffineLinear(int)') | True, if _all_ geometrical cells which make up this logical cell are affine-linear. <br/> |
