#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.ComputePartitionHilbert(IList&lt;int[]&gt;, int, bool) Method
Computes a grid partitioning (which cell should be on which processor) based on a Hilbertcurve of maximum order (64 bit>nBit*nDim).  
Note: The identification of barycenter only works for rectangular-shaped cells.  
```csharp
public int[] ComputePartitionHilbert(System.Collections.Generic.IList<int[]> localcellCosts=null, int Functype=0, bool adjustRefinement=false);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ComputePartitionHilbert(System_Collections_Generic_IList_int____int_bool)_localcellCosts'></a>
`localcellCosts` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ComputePartitionHilbert(System_Collections_Generic_IList_int____int_bool)_Functype'></a>
`Functype` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ComputePartitionHilbert(System_Collections_Generic_IList_int____int_bool)_adjustRefinement'></a>
`adjustRefinement` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
