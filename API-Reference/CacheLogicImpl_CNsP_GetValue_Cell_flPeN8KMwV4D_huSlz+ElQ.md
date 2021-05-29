#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[CacheLogicImpl_CNsP](CacheLogicImpl_CNsP.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP')
## CacheLogicImpl_CNsP.GetValue_Cell(NodeSet, int, int, int) Method
returns the values for node set [NS](CacheLogicImpl_CNsP_GetValue_Cell_flPeN8KMwV4D_huSlz+ElQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_NS 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int, int).NS'),  
in the cells (with local index) [j0](CacheLogicImpl_CNsP_GetValue_Cell_flPeN8KMwV4D_huSlz+ElQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int, int).j0') (including)  
to [j0](CacheLogicImpl_CNsP_GetValue_Cell_flPeN8KMwV4D_huSlz+ElQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int, int).j0')+[Len](CacheLogicImpl_CNsP_GetValue_Cell_flPeN8KMwV4D_huSlz+ElQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_Len 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int, int).Len') (excluding).  
```csharp
public ilPSP.MultidimensionalArray GetValue_Cell(BoSSS.Foundation.NodeSet NS, int j0, int Len, int Degree);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
the node set.
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the first cell to evaluate
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells to evaluate
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_Degree'></a>
`Degree` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Polynomial degree
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
### Remarks
This method returns, if available, cached values  or it re-computes them by  
calling [BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.m_ComputeValues](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.m_ComputeValues 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.m_ComputeValues').  
