#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData').[Parallelization](AggregationGridData_Parallelization.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization')
## AggregationGridData.Parallelization.SendCommLists Property
local cell indices (only border cells) which must be send to  
other processors; for each processor, the communication list is  
stored in ascending order.<br />
```csharp
public int[][] SendCommLists { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [SendCommLists](IParallelization_SendCommLists.md 'BoSSS.Foundation.Grid.IParallelization.SendCommLists')  
### Remarks
- 1st index: target processor; if the 'p'-th entry is null, there  
is no communication with processor 'p'  
- 2nd index: enumeration;  
- content: local cell index  
