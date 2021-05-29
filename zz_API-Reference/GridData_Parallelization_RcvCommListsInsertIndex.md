#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[Parallelization](GridData_Parallelization.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization')
## GridData.Parallelization.RcvCommListsInsertIndex Property
for each process, a local cell index at which items received  
from other processes should be inserted;  
index: MPI process rank of process from which data is received;  
```csharp
public int[] RcvCommListsInsertIndex { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [RcvCommListsInsertIndex](IParallelization_RcvCommListsInsertIndex.md 'BoSSS.Foundation.Grid.IParallelization.RcvCommListsInsertIndex')  
