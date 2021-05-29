#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.NegogiateOwnership(MPI_Comm, Tuple&lt;int,int&gt;[][], int[], int, int, int, int, int, int[][], int[][], Tuple&lt;int,int&gt;[]) Method
Negogiation of MPI-Ownership for 'items' (e.g. vertices or edges).  
```csharp
private static void NegogiateOwnership(MPI.Wrappers.MPI_Comm comm, System.Tuple<int,int>[][] ItemIndicesOnOtherProcessors, out int[] ItemPermutation, out int NoOfPureLocal, out int NoOfRelayed, out int NoOfBorrowed, out int NoOfPeriodicElim, out int NoOfExternal, out int[][] SendLists, out int[][] InsertLists, out System.Tuple<int,int>[] LocalDuplicates);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_comm'></a>
`comm` [MPI.Wrappers.MPI_Comm](https://docs.microsoft.com/en-us/dotnet/api/MPI.Wrappers.MPI_Comm 'MPI.Wrappers.MPI_Comm')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_ItemIndicesOnOtherProcessors'></a>
`ItemIndicesOnOtherProcessors` [System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_ItemPermutation'></a>
`ItemPermutation` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_NoOfPureLocal'></a>
`NoOfPureLocal` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_NoOfRelayed'></a>
`NoOfRelayed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_NoOfBorrowed'></a>
`NoOfBorrowed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_NoOfPeriodicElim'></a>
`NoOfPeriodicElim` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_NoOfExternal'></a>
`NoOfExternal` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_SendLists'></a>
`SendLists` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_InsertLists'></a>
`InsertLists` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_NegogiateOwnership(MPI_Wrappers_MPI_Comm_System_Tuple_int_int______int___int_int_int_int_int_int_____int_____System_Tuple_int_int___)_LocalDuplicates'></a>
`LocalDuplicates` [System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
