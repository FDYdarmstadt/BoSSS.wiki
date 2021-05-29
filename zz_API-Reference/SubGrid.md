#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## SubGrid Class
denoted a subset of the computational grid  
```csharp
public class SubGrid
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SubGrid  

| Constructors | |
| :--- | :--- |
| [SubGrid(CellMask)](SubGrid__ctor_rrCThNwhUTpMqbQX7p3EPg.md 'BoSSS.Foundation.Grid.SubGrid.SubGrid(BoSSS.Foundation.Grid.CellMask)') | ctor<br/> |

| Fields | |
| :--- | :--- |
| [m_NoOfGhostCells](SubGrid_m_NoOfGhostCells.md 'BoSSS.Foundation.Grid.SubGrid.m_NoOfGhostCells') | [NoOfGhostCells](SubGrid_NoOfGhostCells.md 'BoSSS.Foundation.Grid.SubGrid.NoOfGhostCells'); computed on demand<br/>             |
| [m_VolumeMask](SubGrid_m_VolumeMask.md 'BoSSS.Foundation.Grid.SubGrid.m_VolumeMask') | [VolumeMask](SubGrid_VolumeMask.md 'BoSSS.Foundation.Grid.SubGrid.VolumeMask'); <br/>             |

| Properties | |
| :--- | :--- |
| [AllEdgesMask](SubGrid_AllEdgesMask.md 'BoSSS.Foundation.Grid.SubGrid.AllEdgesMask') | all edges with at least one cell in [VolumeMask](SubGrid_VolumeMask.md 'BoSSS.Foundation.Grid.SubGrid.VolumeMask') |
| [BoundaryEdgesMask](SubGrid_BoundaryEdgesMask.md 'BoSSS.Foundation.Grid.SubGrid.BoundaryEdgesMask') | all edges on the boundary of the subgrid<br/> |
| [GlobalNoOfCells](SubGrid_GlobalNoOfCells.md 'BoSSS.Foundation.Grid.SubGrid.GlobalNoOfCells') | number of cells in the sub-grid (over all MPI processes)<br/> |
| [GridData](SubGrid_GridData.md 'BoSSS.Foundation.Grid.SubGrid.GridData') | the grid that this object is associated with<br/> |
| [h_maxSubGrd](SubGrid_h_maxSubGrd.md 'BoSSS.Foundation.Grid.SubGrid.h_maxSubGrd') | maximum cell diameter over all cells in the subgrid<br/>[GridData.CellData.h_max](https://docs.microsoft.com/en-us/dotnet/api/GridData.CellData.h_max 'GridData.CellData.h_max') |
| [h_minSubGrd](SubGrid_h_minSubGrd.md 'BoSSS.Foundation.Grid.SubGrid.h_minSubGrd') | minimum cell diameter over all cells in the subgrid<br/>[GridData.CellData.h_min](https://docs.microsoft.com/en-us/dotnet/api/GridData.CellData.h_min 'GridData.CellData.h_min') |
| [InnerEdgesMask](SubGrid_InnerEdgesMask.md 'BoSSS.Foundation.Grid.SubGrid.InnerEdgesMask') | only edges between cells in [VolumeMask](SubGrid_VolumeMask.md 'BoSSS.Foundation.Grid.SubGrid.VolumeMask') (see also [AllEdgesMask](SubGrid_AllEdgesMask.md 'BoSSS.Foundation.Grid.SubGrid.AllEdgesMask'));<br/> |
| [LocalCellIndex2SubgridIndex](SubGrid_LocalCellIndex2SubgridIndex.md 'BoSSS.Foundation.Grid.SubGrid.LocalCellIndex2SubgridIndex') | mapping from local (within the current MPI process) cell indices to<br/>the subgrid;<br /><br/>index: a local cell index , i.e. 0 ≤  <<br/>[GridData.CellData.NoOfCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.CellData.NoOfCells 'GridData.CellData.NoOfCells');<br /><br/>content: a subgrid index , i.e. 0 ≤  <<br/>[LocalNoOfCells](SubGrid_LocalNoOfCells.md 'BoSSS.Foundation.Grid.SubGrid.LocalNoOfCells'), or a negative number if cell<br/> is not contained in the subgrid.;<br/> |
| [LocalNoOfCells](SubGrid_LocalNoOfCells.md 'BoSSS.Foundation.Grid.SubGrid.LocalNoOfCells') | number of cells in the sub-grid (on current MPI process)<br/> |
| [LocalNoOfCells_WithExternal](SubGrid_LocalNoOfCells_WithExternal.md 'BoSSS.Foundation.Grid.SubGrid.LocalNoOfCells_WithExternal') | number of cells in the sub-grid (on current MPI process), including external/ghost cells<br/> |
| [NoOfGhostCells](SubGrid_NoOfGhostCells.md 'BoSSS.Foundation.Grid.SubGrid.NoOfGhostCells') | number of external/ghost cells<br/> |
| [SubgridIndex2LocalCellIndex](SubGrid_SubgridIndex2LocalCellIndex.md 'BoSSS.Foundation.Grid.SubGrid.SubgridIndex2LocalCellIndex') | mapping from subgrid indices to local (within the current MPI<br/>process) cell indices;<br /><br/>index: a subgrid index , i.e. 0 ≤  <<br/>[LocalNoOfCells](SubGrid_LocalNoOfCells.md 'BoSSS.Foundation.Grid.SubGrid.LocalNoOfCells'), or a negative number if cell<br/> is not contained in the subgrid;<br /><br/>content: a local cell index , i.e. 0 ≤<br/> < [GridData.CellData.NoOfCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.CellData.NoOfCells 'GridData.CellData.NoOfCells');<br/> |
| [Volume](SubGrid_Volume.md 'BoSSS.Foundation.Grid.SubGrid.Volume') | measure of all cells within the subgrid<br/> |
| [VolumeMask](SubGrid_VolumeMask.md 'BoSSS.Foundation.Grid.SubGrid.VolumeMask') | all cells in the sub-grid<br/> |

| Methods | |
| :--- | :--- |
| [Complement()](SubGrid_Complement().md 'BoSSS.Foundation.Grid.SubGrid.Complement()') | the complement of this Subgrid<br/> |
| [CompressOperatorMatrix(MsrMatrix, int, int)](SubGrid_CompressOperatorMatrix_wTlCfq7CPeyi_ey1NXcd0A.md 'BoSSS.Foundation.Grid.SubGrid.CompressOperatorMatrix(ilPSP.LinSolvers.MsrMatrix, int, int)') |  |
| [CompressVector&lt;T1,T2&gt;(T2, T1, int)](SubGrid_CompressVector_YjamL+IjVstrwD71SrvUuQ.md 'BoSSS.Foundation.Grid.SubGrid.CompressVector&lt;T1,T2&gt;(T2, T1, int)') |  |
| [CompressVector&lt;T1&gt;(T1, int)](SubGrid_CompressVector_1B4SqpiGSp99nyVFfzg0Wg.md 'BoSSS.Foundation.Grid.SubGrid.CompressVector&lt;T1&gt;(T1, int)') |  |
| [ComputeLocalCellIndex2SubgridIndex()](SubGrid_ComputeLocalCellIndex2SubgridIndex().md 'BoSSS.Foundation.Grid.SubGrid.ComputeLocalCellIndex2SubgridIndex()') | Computes [LocalCellIndex2SubgridIndex](SubGrid_LocalCellIndex2SubgridIndex.md 'BoSSS.Foundation.Grid.SubGrid.LocalCellIndex2SubgridIndex'). Invokes<br/>[ComputeSubgridIndex2LocalCellIndex()](SubGrid_ComputeSubgridIndex2LocalCellIndex().md 'BoSSS.Foundation.Grid.SubGrid.ComputeSubgridIndex2LocalCellIndex()') which requires MPI<br/>communication.<br/> |
| [ComputeSubgridIndex2LocalCellIndex()](SubGrid_ComputeSubgridIndex2LocalCellIndex().md 'BoSSS.Foundation.Grid.SubGrid.ComputeSubgridIndex2LocalCellIndex()') | Computes [SubgridIndex2LocalCellIndex](SubGrid_SubgridIndex2LocalCellIndex.md 'BoSSS.Foundation.Grid.SubGrid.SubgridIndex2LocalCellIndex') |
| [TestMatrixDependency(MsrMatrix, UnsetteledCoordinateMapping, UnsetteledCoordinateMapping, int)](SubGrid_TestMatrixDependency_5KMcqCqwlTnuVZ1d+LN+pg.md 'BoSSS.Foundation.Grid.SubGrid.TestMatrixDependency(ilPSP.LinSolvers.MsrMatrix, BoSSS.Foundation.UnsetteledCoordinateMapping, BoSSS.Foundation.UnsetteledCoordinateMapping, int)') | Tests if a matrix (associated with some operator) depends only on values in this sub-grid,<br/>or not.<br/> |
| [UncompressVector&lt;T1,T2&gt;(T1, T2, int)](SubGrid_UncompressVector_fjcsTQKgXykv4H65ZHSyUA.md 'BoSSS.Foundation.Grid.SubGrid.UncompressVector&lt;T1,T2&gt;(T1, T2, int)') |  |
