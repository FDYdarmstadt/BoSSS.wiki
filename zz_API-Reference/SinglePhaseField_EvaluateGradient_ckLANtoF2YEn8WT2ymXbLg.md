#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SinglePhaseField](SinglePhaseField.md 'BoSSS.Foundation.SinglePhaseField')
## SinglePhaseField.EvaluateGradient(int, int, NodeSet, MultidimensionalArray, int, double) Method
Evaluates the gradient of the field;  
```csharp
public override void EvaluateGradient(int j0, int Len, BoSSS.Foundation.NodeSet NS, ilPSP.MultidimensionalArray result, int ResultCellindexOffset, double ResultPreScale);
```
#### Parameters
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local index of the first cell to evaluate
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to evaluate
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
As usual, the node set.  
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
on exit, result of the evaluations are accumulated there;  
the original content is scaled by [ResultPreScale](SinglePhaseField_EvaluateGradient_ckLANtoF2YEn8WT2ymXbLg.md#BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultPreScale 'BoSSS.Foundation.SinglePhaseField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).ResultPreScale');  
1st index: cell index minus [j0](SinglePhaseField_EvaluateGradient_ckLANtoF2YEn8WT2ymXbLg.md#BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_j0 'BoSSS.Foundation.SinglePhaseField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).j0');  
2nd index: node index;  
3rd index: spatial coordinate;  
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultCellindexOffset'></a>
`ResultCellindexOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
an offset for the first index of [result](SinglePhaseField_EvaluateGradient_ckLANtoF2YEn8WT2ymXbLg.md#BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.SinglePhaseField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).result');  
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultPreScale'></a>
`ResultPreScale` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
see [result](SinglePhaseField_EvaluateGradient_ckLANtoF2YEn8WT2ymXbLg.md#BoSSS_Foundation_SinglePhaseField_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.SinglePhaseField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).result')
  
