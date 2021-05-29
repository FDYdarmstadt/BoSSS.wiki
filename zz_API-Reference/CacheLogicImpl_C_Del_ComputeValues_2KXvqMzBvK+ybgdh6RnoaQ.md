#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[CacheLogicImpl_C](CacheLogicImpl_C.md 'BoSSS.Foundation.Caching.CacheLogicImpl_C')
## CacheLogicImpl_C.Del_ComputeValues(int, int) Delegate
Implementers should override this method for the computation of  
values which are not in the cache.  
```csharp
public delegate ilPSP.MultidimensionalArray CacheLogicImpl_C.Del_ComputeValues(int j0, int Len);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_C_Del_ComputeValues(int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the first cell to evaluate
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_C_Del_ComputeValues(int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells to evaluate
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
