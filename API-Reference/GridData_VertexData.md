#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.VertexData Class
Data about the vertices  
```csharp
public class GridData.VertexData :
BoSSS.Foundation.Grid.IVertexData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; VertexData  

Implements [IVertexData](IVertexData.md 'BoSSS.Foundation.Grid.IVertexData')  

| Constructors | |
| :--- | :--- |
| [VertexData(GridData)](GridData_VertexData__ctor_QGuydF5s6D2iaX6VJ_bg_A.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.VertexData(BoSSS.Foundation.Grid.Classic.GridData)') | ctor<br/> |

| Fields | |
| :--- | :--- |
| [m_owner](GridData_VertexData_m_owner.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.m_owner') | pointer to owner object<br/> |

| Properties | |
| :--- | :--- |
| [Coordinates](GridData_VertexData_Coordinates.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.Coordinates') | all vertices/nodes of the gird;<br/> |
| [Count](GridData_VertexData_Count.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.Count') | Number of Vertices on local MPI process<br/> |
| [NodePartitioning](GridData_VertexData_NodePartitioning.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NodePartitioning') | partitioning of nodes across MPI processes<br/> |
| [NoOfBorrowed](GridData_VertexData_NoOfBorrowed.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfBorrowed') | Number of shared vertices (used by locally updated cells AND<br/>external cells) which are 'owned' by other MPI process.<br/> |
| [NoOfExternal](GridData_VertexData_NoOfExternal.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfExternal') | Number of Vertices which are used only by external cells;<br/> |
| [NoOfNodes4LocallyUpdatedCells](GridData_VertexData_NoOfNodes4LocallyUpdatedCells.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfNodes4LocallyUpdatedCells') | Number of nodes that are used by locally updated cells.<br/> |
| [NoOfOwned](GridData_VertexData_NoOfOwned.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfOwned') | Number of vertices which are 'owned' by the current MPI process<br/> |
| [NoOfPeriodicElim](GridData_VertexData_NoOfPeriodicElim.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfPeriodicElim') | Number of nodes which are identical to others via the peridicity relations of the grid.<br/> |
| [NoOfPurelyLocal](GridData_VertexData_NoOfPurelyLocal.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfPurelyLocal') | Number of vertices which are used only by locally updated cells;<br/> |
| [NoOfRelayed](GridData_VertexData_NoOfRelayed.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfRelayed') | Number of shared vertices (used by locally updated cells AND<br/>external cells) which are 'owned' by the current MPI process.<br/> |
| [VertexInsertLists](GridData_VertexData_VertexInsertLists.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.VertexInsertLists') | content: where the borrowed vertices received by other<br/>processors must be inserted <br/> - 1st index: MPI rank of target processor 'R' <br/> - 2nd index: enumeration<br/> |
| [VertexSendLists](GridData_VertexData_VertexSendLists.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.VertexSendLists') | content: which of the relayed vertices must be send to<br/>other processors<br/> - 1st index: MPI rank of target processor 'R' <br/> - 2nd index: enumeration<br/> |
| [VerticeToCell](GridData_VertexData_VerticeToCell.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.VerticeToCell') | For each vertex, the local indices of the adjacent cells;<br/> - 1st index: local vertex index<br/> - 2nd index: collection<br/> |

| Methods | |
| :--- | :--- |
| [CollectVertices(GridData, int[][], MultidimensionalArray, double[], bool)](GridData_VertexData_CollectVertices_2exDkC9qyGDqOYR3wvCvSQ.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.CollectVertices(BoSSS.Foundation.Grid.Classic.GridData, int[][], ilPSP.MultidimensionalArray, double[], bool)') | Computes a unique list of all nodes/vertices of all cells.<br/> |
| [Init_VerticeToCell()](GridData_VertexData_Init_VerticeToCell().md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.Init_VerticeToCell()') | init code for [VerticeToCell](GridData_VertexData_VerticeToCell.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.VerticeToCell').<br/> |
| [NodeCorrespondence(MultidimensionalArray, AffineTrafo, MultidimensionalArray, double)](GridData_VertexData_NodeCorrespondence_2mescN4LhIhvPD0GdBf5pQ.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NodeCorrespondence(ilPSP.MultidimensionalArray, BoSSS.Platform.LinAlg.AffineTrafo, ilPSP.MultidimensionalArray, double)') | Geometrical matching of nodes.<br/> |
