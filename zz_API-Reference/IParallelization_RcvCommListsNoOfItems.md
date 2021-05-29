#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IParallelization](IParallelization.md 'BoSSS.Foundation.Grid.IParallelization')
## IParallelization.RcvCommListsNoOfItems Property
For each process, the number of cells that are received from  
this process  
- index: MPI process rank of process from which data is received  
- content: number of cells  
```csharp
int[] RcvCommListsNoOfItems { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
