#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.Redistribute(IDatabaseDriver, GridPartType, string) Method
Driver method for grid redistribution; this includes   
- computing a new partition (e.g. by [ComputePartitionMETIS(int[], int)](GridCommons_ComputePartitionMETIS_8yYJT7KdWqy4nfNXmswF1A.md 'BoSSS.Foundation.Grid.Classic.GridCommons.ComputePartitionMETIS(int[], int)'), [ComputePartitionHilbert(IList&lt;int[]&gt;, int, bool)](GridCommons_ComputePartitionHilbert_ovzdGTh10KZMlt8tji6z4w.md 'BoSSS.Foundation.Grid.Classic.GridCommons.ComputePartitionHilbert(System.Collections.Generic.IList&lt;int[]&gt;, int, bool)'))   
  *or* loading a predefined partition [PredefinedGridPartitioning](GridCommons_PredefinedGridPartitioning.md 'BoSSS.Foundation.Grid.Classic.GridCommons.PredefinedGridPartitioning') from the database  
- application of this partition to this grid, by a call to [RedistributeGrid(int[])](GridCommons_RedistributeGrid_AembBEPTKfzCNIF1QYExKg.md 'BoSSS.Foundation.Grid.Classic.GridCommons.RedistributeGrid(int[])')
```csharp
public void Redistribute(BoSSS.Foundation.IO.IDatabaseDriver iom, BoSSS.Foundation.Grid.GridPartType method, string PartOptions);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_Redistribute(BoSSS_Foundation_IO_IDatabaseDriver_BoSSS_Foundation_Grid_GridPartType_string)_iom'></a>
`iom` [IDatabaseDriver](IDatabaseDriver.md 'BoSSS.Foundation.IO.IDatabaseDriver')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_Redistribute(BoSSS_Foundation_IO_IDatabaseDriver_BoSSS_Foundation_Grid_GridPartType_string)_method'></a>
`method` [GridPartType](GridPartType.md 'BoSSS.Foundation.Grid.GridPartType')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_Redistribute(BoSSS_Foundation_IO_IDatabaseDriver_BoSSS_Foundation_Grid_GridPartType_string)_PartOptions'></a>
`PartOptions` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  

Implements [Redistribute(IDatabaseDriver, GridPartType, string)](IGrid_Redistribute_sWSUZligkxTcKAKjGQG3tQ.md 'BoSSS.Foundation.Grid.IGrid.Redistribute(BoSSS.Foundation.IO.IDatabaseDriver, BoSSS.Foundation.Grid.GridPartType, string)')  
