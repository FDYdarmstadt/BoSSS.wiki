#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.Parallelization Class
Contains information for MPI parallelization.  
```csharp
public class GridData.Parallelization :
BoSSS.Foundation.Grid.IParallelization
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Parallelization  

Implements [IParallelization](IParallelization.md 'BoSSS.Foundation.Grid.IParallelization')  

| Constructors | |
| :--- | :--- |
| [Parallelization(IGridData)](GridData_Parallelization__ctor_SUcy3SidBli4kXfueYoGmQ.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.Parallelization(BoSSS.Foundation.Grid.IGridData)') | ctor<br/> |

| Fields | |
| :--- | :--- |
| [m_owner](GridData_Parallelization_m_owner.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.m_owner') | pointer to owner object<br/> |

| Properties | |
| :--- | :--- |
| [ExternalCells](GridData_Parallelization_ExternalCells.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.ExternalCells') | data of external cells<br/> |
| [Global2LocalIdx](GridData_Parallelization_Global2LocalIdx.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.Global2LocalIdx') | Conversion of global cell indices to local cell indices, <br/>i.e. the inverse of [GlobalIndicesExternalCells](GridData_Parallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.GlobalIndicesExternalCells'). <br/> - keys: global indices of external/ghost cells <br/> - values: local indices of external/ghost cells<br/> |
| [GlobalIndicesExternalCells](GridData_Parallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.GlobalIndicesExternalCells') | Global indices of external cells (local indices j in the range<br/>[NoOfLocalUpdatedCells](GridData_CellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.NoOfLocalUpdatedCells') <= j <<br/>[Count](GridData_CellData_Count.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.Count')); Note that there is an index<br/>offset, so the entry at index 0 is the global index of cell at<br/>local index [NoOfLocalUpdatedCells](GridData_CellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.NoOfLocalUpdatedCells');<br/>See also [GlobalIndicesExternalCells](GridData_Parallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.GlobalIndicesExternalCells');<br/> |
| [ProcessesToReceiveFrom](GridData_Parallelization_ProcessesToReceiveFrom.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.ProcessesToReceiveFrom') | List of processes (MPI ranks) which send data to this process.<br/> |
| [ProcessesToSendTo](GridData_Parallelization_ProcessesToSendTo.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.ProcessesToSendTo') | list of processes (MPI ranks) which receive data from this process<br/>- index: enumeration<br/>- content: MPI process rank<br/> |
| [RcvCommListsInsertIndex](GridData_Parallelization_RcvCommListsInsertIndex.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.RcvCommListsInsertIndex') | for each process, a local cell index at which items received<br/>from other processes should be inserted;<br/>index: MPI process rank of process from which data is received;<br/> |
| [RcvCommListsNoOfItems](GridData_Parallelization_RcvCommListsNoOfItems.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.RcvCommListsNoOfItems') | for each process, the number of cells that are received from<br/>this process<br/>index: MPI process rank of process from which data is received;<br/> |
| [SendCommLists](GridData_Parallelization_SendCommLists.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.SendCommLists') | local cell indices (only border cells) which must be send to<br/>other processors; for each processor, the communication list is<br/>stored in ascending order.<br /> |

| Methods | |
| :--- | :--- |
| [GetGlobalCellIndex(int)](GridData_Parallelization_GetGlobalCellIndex_SRDiiI9rDYmHQPFmG8vRFg.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.GetGlobalCellIndex(int)') | conversion of local cell indices to global ones<br/> |
| [GetLocalCellIndex(long)](GridData_Parallelization_GetLocalCellIndex_B+WJVfumNW_P7OFFc0COiw.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization.GetLocalCellIndex(long)') | Conversion of global cell indices to local cell indices<br/> |
