#### [BoSSS.Foundation](index.md 'index')
## BoSSS.Foundation.Grid.Classic Namespace

| Classes | |
| :--- | :--- |
| [BCElement](BCElement.md 'BoSSS.Foundation.Grid.Classic.BCElement') | Represents a boundary element of the physical domain (i.e., an element<br/>where boundary conditions are applied).<br/> |
| [Cell](Cell.md 'BoSSS.Foundation.Grid.Classic.Cell') | Represents one cell in physical domain<br/> |
| [Element](Element.md 'BoSSS.Foundation.Grid.Classic.Element') | Base class for elements for the physical domain.<br/> |
| [GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons') | Defines basic grid information which are used to create a<br/>[GridData](GridCommons_GridData.md 'BoSSS.Foundation.Grid.Classic.GridCommons.GridData') object.<br/> |
| [GridCorrelation](GridCorrelation.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation') | Mapping of an old to a new grid under adaptive mesh refinement (see [GridData.Adapt(IEnumerable<int>, IEnumerable<int[]>)](https://docs.microsoft.com/en-us/dotnet/api/GridData.Adapt#GridData_Adapt_IEnumerable<int>, IEnumerable<int[]>_ 'GridData.Adapt(IEnumerable<int>, IEnumerable<int[]>)').<br/> |
| [GridCorrelation.ApplyToVector_Helper&lt;I&gt;](GridCorrelation_ApplyToVector_Helper_I_.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.ApplyToVector_Helper&lt;I&gt;') | Data structure used in [BoSSS.Foundation.Grid.Classic.GridCorrelation.ApplyToVector&lt;&gt;.Collections.Generic.IList{&lt;&gt;.Collections.Generic.IList{&lt;&gt;.IPartitioning)](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.Classic.GridCorrelation.ApplyToVector--1#BoSSS_Foundation_Grid_Classic_GridCorrelation_ApplyToVector__1_System_Collections_Generic_IList{__0},System_Collections_Generic_IList{__0[]},ilPSP_IPartitioning_ 'BoSSS.Foundation.Grid.Classic.GridCorrelation.ApplyToVector``1(System.Collections.Generic.IList{``0},System.Collections.Generic.IList{``0[]},ilPSP.IPartitioning)').<br/> |
| [GridCorrelation.GetTargetMapping_Helper](GridCorrelation_GetTargetMapping_Helper.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GetTargetMapping_Helper') | Data structure used in [GetTargetMappingIndex(int[][], IPartitioning)](https://docs.microsoft.com/en-us/dotnet/api/GetTargetMappingIndex#GetTargetMappingIndex_int[][], IPartitioning_ 'GetTargetMappingIndex(int[][], IPartitioning)').<br/> |
| [GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData') | Contains extended information about the computational grid <br/>(stored in [GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')-objects), which are not stored on<br/>disk but computed at run-time, i.e. load-time. This information is<br/>essential for the Discontinuous Galerkin algorithms.<br/> |
| [GridData._BasisData](GridData__BasisData.md 'BoSSS.Foundation.Grid.Classic.GridData._BasisData') | common, heavy-weighted data for all [Basis](Basis.md 'BoSSS.Foundation.Basis')-objects.<br/> |
| [GridData.CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData') | all metrics which are associated to one cell<br/> |
| [GridData.EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData') | metrics and operations which are associated to edges<br/> |
| [GridData.Helper](GridData_Helper.md 'BoSSS.Foundation.Grid.Classic.GridData.Helper') |  |
| [GridData.Parallelization](GridData_Parallelization.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization') | Contains information for MPI parallelization.<br/> |
| [GridData.VertexData](GridData_VertexData.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData') | Data about the vertices<br/> |
| [GridData.VertexData.VertexSharingData](GridData_VertexData_VertexSharingData.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.VertexSharingData') | Work-around for a bug in Mono that has problems<br/>(de)serializing staggered arrays<br/> |

| Structs | |
| :--- | :--- |
| [CellFaceTag](CellFaceTag.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag') | carries information which is 'tagged' onto the faces of cells<br/> |
| [GridCommons.GridBox](GridCommons_GridBox.md 'BoSSS.Foundation.Grid.Classic.GridCommons.GridBox') | Needed for a simplified creation of a hanging nodes grid.<br/>Note: stores only a BoundingBox [BoSSS.Platform.Utils.Geom.BoundingBox](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.Utils.Geom.BoundingBox 'BoSSS.Platform.Utils.Geom.BoundingBox') and the <br/>number of Cells in x and y direction <br/> |
| [GridCommons.GridPartitioningVector](GridCommons_GridPartitioningVector.md 'BoSSS.Foundation.Grid.Classic.GridCommons.GridPartitioningVector') | values of [m_PredefinedGridPartitioning](GridCommons_m_PredefinedGridPartitioning.md 'BoSSS.Foundation.Grid.Classic.GridCommons.m_PredefinedGridPartitioning') |
| [GridCommons.Neighbour](GridCommons_Neighbour.md 'BoSSS.Foundation.Grid.Classic.GridCommons.Neighbour') | return values of [GetCellNeighbourship(bool)](GridCommons_GetCellNeighbourship_vQtyvJZ4ASBgKB7JiO7VOA.md 'BoSSS.Foundation.Grid.Classic.GridCommons.GetCellNeighbourship(bool)').<br/> |
| [GridCommons.NodeCellIndexPair](GridCommons_NodeCellIndexPair.md 'BoSSS.Foundation.Grid.Classic.GridCommons.NodeCellIndexPair') | Helper that wraps a node index with an associated global id of a<br/>cell that uses this particular node.<br/> |
| [GridCommons.NodeCellListPair](GridCommons_NodeCellListPair.md 'BoSSS.Foundation.Grid.Classic.GridCommons.NodeCellListPair') | Helper that wraps a node index with a list of global ids of cells<br/>that share this node<br/> |
| [GridData.EdgeData.ComputeEdgesHelper](GridData_EdgeData_ComputeEdgesHelper.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.ComputeEdgesHelper') | helper structure used in [CollectEdges()](GridData_EdgeData_CollectEdges().md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.CollectEdges()');<br/> |
