#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[CacheLogicImpl_C](CacheLogicImpl_C.md 'BoSSS.Foundation.Caching.CacheLogicImpl_C')
## CacheLogicImpl_C.GetValue_Cell(int, int) Method
returns the values in the cells (with local index)  
[j0](CacheLogicImpl_C_GetValue_Cell_fEENQcQdbCM8AXElifLU7Q.md#BoSSS_Foundation_Caching_CacheLogicImpl_C_GetValue_Cell(int_int)_j0 'BoSSS.Foundation.Caching.CacheLogicImpl_C.GetValue_Cell(int, int).j0') (including) to  
[j0](CacheLogicImpl_C_GetValue_Cell_fEENQcQdbCM8AXElifLU7Q.md#BoSSS_Foundation_Caching_CacheLogicImpl_C_GetValue_Cell(int_int)_j0 'BoSSS.Foundation.Caching.CacheLogicImpl_C.GetValue_Cell(int, int).j0')+[Len](CacheLogicImpl_C_GetValue_Cell_fEENQcQdbCM8AXElifLU7Q.md#BoSSS_Foundation_Caching_CacheLogicImpl_C_GetValue_Cell(int_int)_Len 'BoSSS.Foundation.Caching.CacheLogicImpl_C.GetValue_Cell(int, int).Len') (excluding).  
```csharp
public ilPSP.MultidimensionalArray GetValue_Cell(int j0, int Len);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_C_GetValue_Cell(int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the first cell to evaluate
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_C_GetValue_Cell(int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells to evaluate
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
### Remarks
This method returns, if available, cached values  or it re-computes them by  
calling [GetValue_Cell(int, int, int)](CacheLogicImpl_CP_GetValue_Cell_k8MQR58zUnhIvcsgjMRfSQ.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CP.GetValue_Cell(int, int, int)').  
