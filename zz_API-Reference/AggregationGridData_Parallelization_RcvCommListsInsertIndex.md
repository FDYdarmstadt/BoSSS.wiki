#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData').[Parallelization](AggregationGridData_Parallelization.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization')
## AggregationGridData.Parallelization.RcvCommListsInsertIndex Property
for each process, a local cell index at which items received  
from other processes should be inserted;  
- index: MPI process rank of process from which data is received;  
- content: local cell index, where the received eitems should be inserted.  
```csharp
public int[] RcvCommListsInsertIndex { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [RcvCommListsInsertIndex](IParallelization_RcvCommListsInsertIndex.md 'BoSSS.Foundation.Grid.IParallelization.RcvCommListsInsertIndex')  
