#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[CacheLogic_CNs](CacheLogic_CNs.md 'BoSSS.Foundation.Caching.CacheLogic_CNs')
## CacheLogic_CNs.ComputeValues(NodeSet, int, int, MultidimensionalArray) Method
Implementers should override this method for the computation of values which are not in the cache.  
```csharp
protected abstract void ComputeValues(BoSSS.Foundation.NodeSet N, int j0, int Len, ilPSP.MultidimensionalArray output);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_ComputeValues(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_N'></a>
`N` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
Nodes at which evaluation should be done.
  
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_ComputeValues(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the first cell to evaluate
  
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_ComputeValues(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells to evaluate
  
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_ComputeValues(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_output'></a>
`output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
reference to storage buffer for result  
  
