#### [BoSSS.Foundation](index.md 'index')
## BoSSS.Foundation.Grid Namespace

| Classes | |
| :--- | :--- |
| [BasisData](BasisData.md 'BoSSS.Foundation.Grid.BasisData') | Common, heavy-weighted data (e.g. evaluation caches, orthonormalization trafo, etc.) for all [Basis](Basis.md 'BoSSS.Foundation.Basis')-objects.<br/> |
| [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask') | masks some cells in a [GridData](https://docs.microsoft.com/en-us/dotnet/api/GridData 'GridData')-object<br/> |
| [EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask') | masks some edges in a [GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')-object<br/> |
| [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask') | The grid mask is one core part of the subgrid framework;<br/>The [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')-object uses<br/>cell masks (see [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask'))<br/>and edge masks (see [EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask'))<br/>to memorize which parts of the whole grid <br/>belong to the subgrid.<br/> |
| [ExecutionMask.ChunkEnumerator](ExecutionMask_ChunkEnumerator.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator') | Enumerates over the execution mask, one [Chunk](Chunk.md 'BoSSS.Foundation.Grid.Chunk') at a<br/>time<br/> |
| [IGrid_Extensions](IGrid_Extensions.md 'BoSSS.Foundation.Grid.IGrid_Extensions') | Various extension methods.<br/> |
| [IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions') | Utility functions regarding [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')-objects.<br/> |
| [Polynomial](Polynomial.md 'BoSSS.Foundation.Grid.Polynomial') | Just from its name, you might guess what this class is good for.<br/> |
| [PolynomialList](PolynomialList.md 'BoSSS.Foundation.Grid.PolynomialList') | A list of polynomials. The purpose of this class is to optimize the <br/>evaluation of polynomials and their derivatives. Since this is usually done<br/>for multiple polynomials at once, optimizations can be made.<br/> |
| [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid') | denoted a subset of the computational grid<br/> |

| Structs | |
| :--- | :--- |
| [Chunk](Chunk.md 'BoSSS.Foundation.Grid.Chunk') | One chunk of a execution mask (see [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask'));<br/> |

| Interfaces | |
| :--- | :--- |
| [IComparableGrid](IComparableGrid.md 'BoSSS.Foundation.Grid.IComparableGrid') | Grid comparison, divided into two parts:<br/>- basic properties: [BasePropertiesComparer](IComparableGrid_BasePropertiesComparer.md 'BoSSS.Foundation.Grid.IComparableGrid.BasePropertiesComparer'), which is cheap<br/>- individual cells: [CellComparer](IComparableGrid_CellComparer.md 'BoSSS.Foundation.Grid.IComparableGrid.CellComparer'), expensive to run<br/> |
| [IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData') | Geometrical properties of cells; in the case of an aggregation grids ([AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData')), <br/>the geometrical properties of the cell parts.<br/> |
| [IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData') |  |
| [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid') | Common interface for all grids<br/> |
| [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData') | Common interface for all kinds of grids/meshes<br/> |
| [ILogicalCellData](ILogicalCellData.md 'BoSSS.Foundation.Grid.ILogicalCellData') | Properties of logical cell; A logical cell can be described as:<br/>- A logical cell may be composed of one or more geometrical parts.<br/>- there is always a single set of DG modes for one logical cell.<br/>- for typical meshes (no aggregation) the relation between logical and geometrical cells is 1:1<br/> |
| [ILogicalEdgeData](ILogicalEdgeData.md 'BoSSS.Foundation.Grid.ILogicalEdgeData') |  |
| [IParallelization](IParallelization.md 'BoSSS.Foundation.Grid.IParallelization') | Common interface for properties required for MPI parallel computation on meshes.<br/> |
| [IVertexData](IVertexData.md 'BoSSS.Foundation.Grid.IVertexData') | Vertices/Nodes of the mesh<br/> |

| Enums | |
| :--- | :--- |
| [CellInfo](CellInfo.md 'BoSSS.Foundation.Grid.CellInfo') | Flags giving additional information on cells.<br/> |
| [EdgeInfo](EdgeInfo.md 'BoSSS.Foundation.Grid.EdgeInfo') | Additional information<br/> |
| [GetCellNeighbours_Mode](GetCellNeighbours_Mode.md 'BoSSS.Foundation.Grid.GetCellNeighbours_Mode') | used by [GetCellNeighbours(IGridData, int, GetCellNeighbours_Mode, int[], int[])](IGridData_Extensions_GetCellNeighbours_RXvsPrX6SDFSBLHCWdxgvw.md 'BoSSS.Foundation.Grid.IGridData_Extensions.GetCellNeighbours(BoSSS.Foundation.Grid.IGridData, int, BoSSS.Foundation.Grid.GetCellNeighbours_Mode, int[], int[])').<br/> |
| [GridPartType](GridPartType.md 'BoSSS.Foundation.Grid.GridPartType') | methods to compute/define a grid distribution<br/> |
| [MaskType](MaskType.md 'BoSSS.Foundation.Grid.MaskType') | For an execution mask ([ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask'), [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask'), [EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')),<br/>whether it refers to logical entities (e.g. aggregation cells) or <br/>geometrical entities (i.e. the parts of an aggregate cell).<br/> |

| Delegates | |
| :--- | :--- |
| [ExecutionMask.ItemInfo(double[], int, int)](ExecutionMask_ItemInfo_e_rc4nwlwjT_vugFimd0fg.md 'BoSSS.Foundation.Grid.ExecutionMask.ItemInfo(double[], int, int)') | used by [ToTxtFile](https://docs.microsoft.com/en-us/dotnet/api/ToTxtFile 'ToTxtFile') |
