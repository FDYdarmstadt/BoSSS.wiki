#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData')
## AggregationGridData.Parallelization Class
Contains information for MPI parallelization.  
```csharp
public class AggregationGridData.Parallelization :
BoSSS.Foundation.Grid.IParallelization
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Parallelization  

Implements [IParallelization](IParallelization.md 'BoSSS.Foundation.Grid.IParallelization')  

| Fields | |
| :--- | :--- |
| [m_owner](AggregationGridData_Parallelization_m_owner.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.m_owner') | pointer to owner object<br/> |

| Properties | |
| :--- | :--- |
| [Global2LocalIdx](AggregationGridData_Parallelization_Global2LocalIdx.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.Global2LocalIdx') | Conversion of global cell indices to local cell indices, <br/>i.e. the inverse of [GlobalIndicesExternalCells](AggregationGridData_Parallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.GlobalIndicesExternalCells'). <br/> - keys: global indices of external/ghost cells <br/> - values: local indices of external/ghost cells<br/> |
| [GlobalIndicesExternalCells](AggregationGridData_Parallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.GlobalIndicesExternalCells') | Global indices of external cells (local indices j in the range<br/>[CellData.NoOfLocalUpdatedCells](https://docs.microsoft.com/en-us/dotnet/api/CellData.NoOfLocalUpdatedCells 'CellData.NoOfLocalUpdatedCells') <= j <<br/>[CellData.NoOfCells](https://docs.microsoft.com/en-us/dotnet/api/CellData.NoOfCells 'CellData.NoOfCells')); Note that there is an index<br/>offset, so the entry at index 0 is the global index of cell at<br/>local index [CellData.NoOfLocalUpdatedCells](https://docs.microsoft.com/en-us/dotnet/api/CellData.NoOfLocalUpdatedCells 'CellData.NoOfLocalUpdatedCells');<br/>See also [GlobalIndicesExternalCells](AggregationGridData_Parallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.GlobalIndicesExternalCells');<br/> |
| [ProcessesToReceiveFrom](AggregationGridData_Parallelization_ProcessesToReceiveFrom.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.ProcessesToReceiveFrom') | List of processes (MPI ranks) which send data to this process.<br/> |
| [ProcessesToSendTo](AggregationGridData_Parallelization_ProcessesToSendTo.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.ProcessesToSendTo') | List of processes (MPI ranks) which receive data from this process.<br/>index: enumeration.<br/> |
| [RcvCommListsInsertIndex](AggregationGridData_Parallelization_RcvCommListsInsertIndex.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.RcvCommListsInsertIndex') | for each process, a local cell index at which items received<br/>from other processes should be inserted;<br/>- index: MPI process rank of process from which data is received;<br/>- content: local cell index, where the received eitems should be inserted.<br/> |
| [RcvCommListsNoOfItems](AggregationGridData_Parallelization_RcvCommListsNoOfItems.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.RcvCommListsNoOfItems') | for each process, the number of cells that are received from<br/>this process<br/>index: MPI process rank of process from which data is received;<br/> |
| [SendCommLists](AggregationGridData_Parallelization_SendCommLists.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.SendCommLists') | local cell indices (only border cells) which must be send to<br/>other processors; for each processor, the communication list is<br/>stored in ascending order.<br /> |

| Methods | |
| :--- | :--- |
| [GetLocalCellIndex(long)](AggregationGridData_Parallelization_GetLocalCellIndex_ZqGxRv6r8XUKOg7U6Iqjug.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.GetLocalCellIndex(long)') | Conversion of global cell indices to local cell indices<br/> |
