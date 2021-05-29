#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[CacheLogic_CNs](CacheLogic_CNs.md 'BoSSS.Foundation.Caching.CacheLogic_CNs')
## CacheLogic_CNs.GetValue_Cell(NodeSet, int, int) Method
returns the values for nodeset [NS](CacheLogic_CNs_GetValue_Cell_QV0A0GH3RspUqjfSivRz8Q.md#BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_NS 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int).NS'),  
in the cells (with local index) [j0](CacheLogic_CNs_GetValue_Cell_QV0A0GH3RspUqjfSivRz8Q.md#BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int).j0') (including)  
to [j0](CacheLogic_CNs_GetValue_Cell_QV0A0GH3RspUqjfSivRz8Q.md#BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int).j0')+[Len](CacheLogic_CNs_GetValue_Cell_QV0A0GH3RspUqjfSivRz8Q.md#BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_Len 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int).Len') (excluding).  
```csharp
public ilPSP.MultidimensionalArray GetValue_Cell(BoSSS.Foundation.NodeSet NS, int j0, int Len);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
the node set.
  
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the first cell to evaluate
  
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells to evaluate
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
### Remarks
This method returns, if available, cached values  or it re-computes them by  
calling [ComputeValues(NodeSet, int, int, MultidimensionalArray)](CacheLogic_CNs_ComputeValues_NhU1MhhdijZ17x+Tc4xnEw.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.ComputeValues(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray)').  
