#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.ComputePartitionParMETIS(IList&lt;int[]&gt;, bool) Method
Computes a grid partitioning (which cell should be on which processor)  
by calling ParMETIS.  
```csharp
public int[] ComputePartitionParMETIS(System.Collections.Generic.IList<int[]> cellWeights=null, bool refineCurrentPartitioning=false);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ComputePartitionParMETIS(System_Collections_Generic_IList_int____bool)_cellWeights'></a>
`cellWeights` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
If not null, defines the (list of) weights associated with each  
cell on this process. If multiple weights are present per cell,  
this implies that there are multiple balance constraints to be  
obeyed by ParMETIS  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ComputePartitionParMETIS(System_Collections_Generic_IList_int____bool)_refineCurrentPartitioning'></a>
`refineCurrentPartitioning` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Refines the current partitioning instead of starting from scratch  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Index: local cell index, content: MPI Processor rank;<br />  
This is the suggestion  
of ParMETIS for the grid partitioning:  
For each local cell index, the returned array contains the MPI  
process rank where the cell should be placed.  
