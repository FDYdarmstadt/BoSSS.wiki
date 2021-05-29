#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[CacheLogicImpl_CP](CacheLogicImpl_CP.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CP')
## CacheLogicImpl_CP.GetValue_Cell(int, int, int) Method
returns the values in the cells (with local index)  
[j0](CacheLogicImpl_CP_GetValue_Cell_k8MQR58zUnhIvcsgjMRfSQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CP_GetValue_Cell(int_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogicImpl_CP.GetValue_Cell(int, int, int).j0') (including) to  
[j0](CacheLogicImpl_CP_GetValue_Cell_k8MQR58zUnhIvcsgjMRfSQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CP_GetValue_Cell(int_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogicImpl_CP.GetValue_Cell(int, int, int).j0')+[Len](CacheLogicImpl_CP_GetValue_Cell_k8MQR58zUnhIvcsgjMRfSQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CP_GetValue_Cell(int_int_int)_Len 'BoSSS.Foundation.Caching.CacheLogicImpl_CP.GetValue_Cell(int, int, int).Len') (excluding).  
```csharp
public ilPSP.MultidimensionalArray GetValue_Cell(int j0, int Len, int degree);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CP_GetValue_Cell(int_int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the first cell to evaluate
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CP_GetValue_Cell(int_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells to evaluate
  
<a name='BoSSS_Foundation_Caching_CacheLogicImpl_CP_GetValue_Cell(int_int_int)_degree'></a>
`degree` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Polynomial degree
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
### Remarks
This method returns, if available, cached values  or it re-computes them by  
calling [BoSSS.Foundation.Caching.CorEP_logic.GetValue(System.Int32,System.Int32,System.Int32)](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Caching.CorEP_logic.GetValue#BoSSS_Foundation_Caching_CorEP_logic_GetValue_System_Int32,System_Int32,System_Int32_ 'BoSSS.Foundation.Caching.CorEP_logic.GetValue(System.Int32,System.Int32,System.Int32)').  
