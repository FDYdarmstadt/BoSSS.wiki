#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[Parallelization](GridData_Parallelization.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization')
## GridData.Parallelization.ProcessesToSendTo Property
list of processes (MPI ranks) which receive data from this process  
- index: enumeration  
- content: MPI process rank  
```csharp
public int[] ProcessesToSendTo { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [ProcessesToSendTo](IParallelization_ProcessesToSendTo.md 'BoSSS.Foundation.Grid.IParallelization.ProcessesToSendTo')  
