#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData').[Parallelization](AggregationGridData_Parallelization.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization')
## AggregationGridData.Parallelization.RcvCommListsNoOfItems Property
for each process, the number of cells that are received from  
this process  
index: MPI process rank of process from which data is received;  
```csharp
public int[] RcvCommListsNoOfItems { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [RcvCommListsNoOfItems](IParallelization_RcvCommListsNoOfItems.md 'BoSSS.Foundation.Grid.IParallelization.RcvCommListsNoOfItems')  
