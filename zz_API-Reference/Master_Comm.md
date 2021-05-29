#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Master](Master.md 'BoSSS.Foundation.Comm.Master')
## Master.Comm Property
the MPI communicator on which the BoSSS context, and the grid, ... 'live' on. Currently,  
this is always [MPI.Wrappers.IMPI_CommConstants.WORLD](https://docs.microsoft.com/en-us/dotnet/api/MPI.Wrappers.IMPI_CommConstants.WORLD 'MPI.Wrappers.IMPI_CommConstants.WORLD').  
```csharp
private MPI.Wrappers.MPI_Comm Comm { get; }
```
#### Property Value
[MPI.Wrappers.MPI_Comm](https://docs.microsoft.com/en-us/dotnet/api/MPI.Wrappers.MPI_Comm 'MPI.Wrappers.MPI_Comm')
