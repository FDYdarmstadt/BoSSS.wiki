#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ConventionalDGField](ConventionalDGField.md 'BoSSS.Foundation.ConventionalDGField')
## ConventionalDGField.EvaluateMean(int, int, MultidimensionalArray, int, double) Method
evaluates the mean value over a cell;  
of course, the mean value doesn't depend on node set or anything like that,  
so no information about that has to be provided.  
```csharp
public override void EvaluateMean(int j0, int Len, ilPSP.MultidimensionalArray result, int ResultCellindexOffset, double ResultPreScale);
```
#### Parameters
<a name='BoSSS_Foundation_ConventionalDGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local index of the first cell to evaluate
  
<a name='BoSSS_Foundation_ConventionalDGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to evaluate
  
<a name='BoSSS_Foundation_ConventionalDGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
on exit, result of the evaluations are accumulated there;  
the original content is scaled by [ResultPreScale](ConventionalDGField_EvaluateMean_ik_hC0g5ATpKVBbLu9bwTg.md#BoSSS_Foundation_ConventionalDGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_ResultPreScale 'BoSSS.Foundation.ConventionalDGField.EvaluateMean(int, int, ilPSP.MultidimensionalArray, int, double).ResultPreScale');  
1st index: cell index minus [j0](ConventionalDGField_EvaluateMean_ik_hC0g5ATpKVBbLu9bwTg.md#BoSSS_Foundation_ConventionalDGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_j0 'BoSSS.Foundation.ConventionalDGField.EvaluateMean(int, int, ilPSP.MultidimensionalArray, int, double).j0');  
  
<a name='BoSSS_Foundation_ConventionalDGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_ResultCellindexOffset'></a>
`ResultCellindexOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
an offset for the first index of [result](ConventionalDGField_EvaluateMean_ik_hC0g5ATpKVBbLu9bwTg.md#BoSSS_Foundation_ConventionalDGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.ConventionalDGField.EvaluateMean(int, int, ilPSP.MultidimensionalArray, int, double).result');  
  
<a name='BoSSS_Foundation_ConventionalDGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_ResultPreScale'></a>
`ResultPreScale` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
see [result](ConventionalDGField_EvaluateMean_ik_hC0g5ATpKVBbLu9bwTg.md#BoSSS_Foundation_ConventionalDGField_EvaluateMean(int_int_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.ConventionalDGField.EvaluateMean(int, int, ilPSP.MultidimensionalArray, int, double).result')
  
