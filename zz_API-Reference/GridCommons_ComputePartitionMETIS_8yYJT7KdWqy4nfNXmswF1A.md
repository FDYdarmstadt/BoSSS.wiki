#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.ComputePartitionMETIS(int[], int) Method
Computes a grid partitioning (which cell should be on which processor)  
using the serial METIS library -- work is only done on MPi rank 0.  
```csharp
public int[] ComputePartitionMETIS(int[] cellWeightsLocal=null, int noOfPartitioningsToChooseFrom=1);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ComputePartitionMETIS(int___int)_cellWeightsLocal'></a>
`cellWeightsLocal` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
If not null, defines the weight associted with each cell on the current process  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ComputePartitionMETIS(int___int)_noOfPartitioningsToChooseFrom'></a>
`noOfPartitioningsToChooseFrom` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Tells METIS to compute  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Index: local cell index, content: MPI Processor rank;<br />  
This is the suggestion  
of ParMETIS for the grid partitioning:  
For each local cell index, the returned array contains the MPI  
process rank where the cell should be placed.  
