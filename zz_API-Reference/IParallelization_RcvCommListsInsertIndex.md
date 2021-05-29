#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IParallelization](IParallelization.md 'BoSSS.Foundation.Grid.IParallelization')
## IParallelization.RcvCommListsInsertIndex Property
For each process, a local cell index at which items received  
from other processes should be inserted;  
- index: MPI process rank of process from which data is received.  
- content: local cell index.  
```csharp
int[] RcvCommListsInsertIndex { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
