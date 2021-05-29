#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Permutation](Permutation.md 'BoSSS.Foundation.Comm.Permutation')
## Permutation.Permutation(long[], MPI_Comm) Constructor
creates a permutation with user-defined entries;  
The "correctness" (each entry occurs exactly once over all processes,  
and the lowest entry is 0 an no number is skipped) is NOT tested;  
```csharp
public Permutation(long[] values, MPI.Wrappers.MPI_Comm comm);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Permutation_Permutation(long___MPI_Wrappers_MPI_Comm)_values'></a>
`values` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
permutation values that are stored on this process
  
<a name='BoSSS_Foundation_Comm_Permutation_Permutation(long___MPI_Wrappers_MPI_Comm)_comm'></a>
`comm` [MPI.Wrappers.MPI_Comm](https://docs.microsoft.com/en-us/dotnet/api/MPI.Wrappers.MPI_Comm 'MPI.Wrappers.MPI_Comm')  
  
