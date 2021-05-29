#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[CacheLogic_CNs](CacheLogic_CNs.md 'BoSSS.Foundation.Caching.CacheLogic_CNs')
## CacheLogic_CNs.Allocate(int, int, NodeSet) Method
Allocates memory to store results from [ComputeValues(NodeSet, int, int, MultidimensionalArray)](CacheLogic_CNs_ComputeValues_NhU1MhhdijZ17x+Tc4xnEw.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.ComputeValues(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray)').  
```csharp
protected abstract ilPSP.MultidimensionalArray Allocate(int i0, int Len, BoSSS.Foundation.NodeSet NS);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_Allocate(int_int_BoSSS_Foundation_NodeSet)_i0'></a>
`i0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Index of first item (edge or cell).
  
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_Allocate(int_int_BoSSS_Foundation_NodeSet)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of items.
  
<a name='BoSSS_Foundation_Caching_CacheLogic_CNs_Allocate(int_int_BoSSS_Foundation_NodeSet)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
Node set.
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Some buffer,   
1st length is expected to be equal to [Len](CacheLogic_CNs_Allocate_Jn4CGhQ7219mP5dxWqfPvw.md#BoSSS_Foundation_Caching_CacheLogic_CNs_Allocate(int_int_BoSSS_Foundation_NodeSet)_Len 'BoSSS.Foundation.Caching.CacheLogic_CNs.Allocate(int, int, BoSSS.Foundation.NodeSet).Len'),  
2nd length is expected to be equal to number of nodes in [NS](CacheLogic_CNs_Allocate_Jn4CGhQ7219mP5dxWqfPvw.md#BoSSS_Foundation_Caching_CacheLogic_CNs_Allocate(int_int_BoSSS_Foundation_NodeSet)_NS 'BoSSS.Foundation.Caching.CacheLogic_CNs.Allocate(int, int, BoSSS.Foundation.NodeSet).NS').  
