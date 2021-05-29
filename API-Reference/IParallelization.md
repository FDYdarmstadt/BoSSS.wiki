#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## IParallelization Interface
Common interface for properties required for MPI parallel computation on meshes.  
```csharp
public interface IParallelization
```

Derived  
&#8627; [Parallelization](AggregationGridData_Parallelization.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization')  
&#8627; [Parallelization](GridData_Parallelization.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization')  

| Properties | |
| :--- | :--- |
| [Global2LocalIdx](IParallelization_Global2LocalIdx.md 'BoSSS.Foundation.Grid.IParallelization.Global2LocalIdx') | Conversion of global cell indices to local cell indices, <br/>i.e. the inverse of [GlobalIndicesExternalCells](IParallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.IParallelization.GlobalIndicesExternalCells'). <br/> - keys: global indices of external/ghost cells <br/> - values: local indices of external/ghost cells<br/> |
| [GlobalIndicesExternalCells](IParallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.IParallelization.GlobalIndicesExternalCells') | Global indices of external cells (local indices j in the range<br/>[NoOfLocalUpdatedCells](ILogicalCellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfLocalUpdatedCells') <= j <<br/>[Count](ILogicalCellData_Count.md 'BoSSS.Foundation.Grid.ILogicalCellData.Count')); Note that there is an index<br/>offset, so the entry at index 0 is the global index of cell at<br/>local index [NoOfLocalUpdatedCells](ILogicalCellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfLocalUpdatedCells');<br/>See also [GlobalIndicesExternalCells](IParallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.IParallelization.GlobalIndicesExternalCells');<br/> |
| [ProcessesToReceiveFrom](IParallelization_ProcessesToReceiveFrom.md 'BoSSS.Foundation.Grid.IParallelization.ProcessesToReceiveFrom') | List of processes (MPI ranks) which send data to this process.<br/> |
| [ProcessesToSendTo](IParallelization_ProcessesToSendTo.md 'BoSSS.Foundation.Grid.IParallelization.ProcessesToSendTo') | list of processes (MPI ranks) which receive data from this process<br/>- index: enumeration<br/>- content: MPI process rank<br/> |
| [RcvCommListsInsertIndex](IParallelization_RcvCommListsInsertIndex.md 'BoSSS.Foundation.Grid.IParallelization.RcvCommListsInsertIndex') | For each process, a local cell index at which items received<br/>from other processes should be inserted;<br/>- index: MPI process rank of process from which data is received.<br/>- content: local cell index.<br/> |
| [RcvCommListsNoOfItems](IParallelization_RcvCommListsNoOfItems.md 'BoSSS.Foundation.Grid.IParallelization.RcvCommListsNoOfItems') | For each process, the number of cells that are received from<br/>this process<br/>- index: MPI process rank of process from which data is received<br/>- content: number of cells<br/> |
| [SendCommLists](IParallelization_SendCommLists.md 'BoSSS.Foundation.Grid.IParallelization.SendCommLists') | Local cell indices (only border cells) which must be send to<br/>other processors; for each processor, the communication list is<br/>stored in ascending order.<br/> |
