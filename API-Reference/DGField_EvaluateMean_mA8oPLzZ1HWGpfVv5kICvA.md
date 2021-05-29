#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.EvaluateMean(int, int, MultidimensionalArray, int, double) Method
evaluates the mean value over a cell;  
of course, the mean value doesn't depend on node set or anything like that,  
so no information about that has to be provided.  
```csharp
public abstract void EvaluateMean(int j0, int Len, ilPSP.MultidimensionalArray result, int ResultCellindexOffset=0, double ResultPreScale=0.0);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local index of the first cell to evaluate
  
<a name='BoSSS_Foundation_DGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to evaluate
  
<a name='BoSSS_Foundation_DGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
on exit, result of the evaluations are accumulated there;  
the original content is scaled by [ResultPreScale](DGField_EvaluateMean_mA8oPLzZ1HWGpfVv5kICvA.md#BoSSS_Foundation_DGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_ResultPreScale 'BoSSS.Foundation.DGField.EvaluateMean(int, int, ilPSP.MultidimensionalArray, int, double).ResultPreScale');  
1st index: cell index minus [j0](DGField_EvaluateMean_mA8oPLzZ1HWGpfVv5kICvA.md#BoSSS_Foundation_DGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_j0 'BoSSS.Foundation.DGField.EvaluateMean(int, int, ilPSP.MultidimensionalArray, int, double).j0');  
  
<a name='BoSSS_Foundation_DGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_ResultCellindexOffset'></a>
`ResultCellindexOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
an offset for the first index of [result](DGField_EvaluateMean_mA8oPLzZ1HWGpfVv5kICvA.md#BoSSS_Foundation_DGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.DGField.EvaluateMean(int, int, ilPSP.MultidimensionalArray, int, double).result');  
  
<a name='BoSSS_Foundation_DGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_ResultPreScale'></a>
`ResultPreScale` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
see [result](DGField_EvaluateMean_mA8oPLzZ1HWGpfVv5kICvA.md#BoSSS_Foundation_DGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.DGField.EvaluateMean(int, int, ilPSP.MultidimensionalArray, int, double).result')
  
