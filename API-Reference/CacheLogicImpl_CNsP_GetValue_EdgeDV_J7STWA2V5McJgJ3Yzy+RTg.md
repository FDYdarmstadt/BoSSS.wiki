#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[CacheLogicImpl_CNsP](CacheLogicImpl_CNsP.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP')
## CacheLogicImpl_CNsP.GetValue_EdgeDV(NodeSet, int, int, int) Method
Double-value (i.e. values for IN- and OUT-cell) evaluation at edges,  
used for properties which ar discontinuous at edges.  
```csharp
public System.Tuple<ilPSP.MultidimensionalArray,ilPSP.MultidimensionalArray> GetValue_EdgeDV(BoSSS.Foundation.NodeSet NS, int e0, int Len, int Degree);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_EdgeDV(BoSSS_Foundation_NodeSet_int_int_int)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_EdgeDV(BoSSS_Foundation_NodeSet_int_int_int)_e0'></a>
`e0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_EdgeDV(BoSSS_Foundation_NodeSet_int_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_EdgeDV(BoSSS_Foundation_NodeSet_int_int_int)_Degree'></a>
`Degree` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
