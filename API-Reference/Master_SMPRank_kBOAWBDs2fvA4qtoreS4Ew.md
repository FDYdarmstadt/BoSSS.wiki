#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Master](Master.md 'BoSSS.Foundation.Comm.Master')
## Master.SMPRank(int) Method
for each MPI rank, a number that identifies the compute node (Symmetric MultiProcessing - node)  
on which the MPI process is allocated  
```csharp
public int SMPRank(int rank);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Master_SMPRank(int)_rank'></a>
`rank` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
an MPI rank, within the current communicator  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
