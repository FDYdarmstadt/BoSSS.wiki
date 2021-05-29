#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.EvaluateGradient(int, int, NodeSet, MultidimensionalArray, int, double) Method
Evaluates the gradient of the field;  
```csharp
public abstract void EvaluateGradient(int j0, int Len, BoSSS.Foundation.NodeSet NodeSet, ilPSP.MultidimensionalArray result, int ResultCellindexOffset=0, double ResultPreScale=0.0);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local index of the first cell to evaluate
  
<a name='BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to evaluate
  
<a name='BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_NodeSet'></a>
`NodeSet` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
as usual, the nodes to evaluate at;  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
on exit, result of the evaluations are accumulated there;  
the original content is scaled by [ResultPreScale](DGField_EvaluateGradient_lilUjapZBjh3DTCsQPyc8A.md#BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultPreScale 'BoSSS.Foundation.DGField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).ResultPreScale');  
1st index: cell index minus [j0](DGField_EvaluateGradient_lilUjapZBjh3DTCsQPyc8A.md#BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_j0 'BoSSS.Foundation.DGField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).j0');  
2nd index: node index;  
3rd index: spatial coordinate;  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultCellindexOffset'></a>
`ResultCellindexOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
an offset for the first index of [result](DGField_EvaluateGradient_lilUjapZBjh3DTCsQPyc8A.md#BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.DGField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).result');  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultPreScale'></a>
`ResultPreScale` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
see [result](DGField_EvaluateGradient_lilUjapZBjh3DTCsQPyc8A.md#BoSSS_Foundation_DGField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.DGField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).result')
  
