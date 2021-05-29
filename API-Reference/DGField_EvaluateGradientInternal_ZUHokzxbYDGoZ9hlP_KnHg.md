#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.EvaluateGradientInternal(int, int, NodeSet, Basis, MultidimensionalArray, int, MultidimensionalArray, double) Method
evaluation of DG field gradient; may be used in derived classes to implement [EvaluateGradient(int, int, NodeSet, MultidimensionalArray, int, double)](DGField_EvaluateGradient_lilUjapZBjh3DTCsQPyc8A.md 'BoSSS.Foundation.DGField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double)').  
```csharp
protected static void EvaluateGradientInternal(int j0, int L, BoSSS.Foundation.NodeSet NS, BoSSS.Foundation.Basis basis, ilPSP.MultidimensionalArray Coördinates, int coördOffset, ilPSP.MultidimensionalArray ResultAcc, double ResultPreScale);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_EvaluateGradientInternal(int_int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Basis_ilPSP_MultidimensionalArray_int_ilPSP_MultidimensionalArray_double)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradientInternal(int_int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Basis_ilPSP_MultidimensionalArray_int_ilPSP_MultidimensionalArray_double)_L'></a>
`L` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradientInternal(int_int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Basis_ilPSP_MultidimensionalArray_int_ilPSP_MultidimensionalArray_double)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradientInternal(int_int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Basis_ilPSP_MultidimensionalArray_int_ilPSP_MultidimensionalArray_double)_basis'></a>
`basis` [Basis](Basis.md 'BoSSS.Foundation.Basis')  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradientInternal(int_int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Basis_ilPSP_MultidimensionalArray_int_ilPSP_MultidimensionalArray_double)_Coördinates'></a>
`Coördinates` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradientInternal(int_int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Basis_ilPSP_MultidimensionalArray_int_ilPSP_MultidimensionalArray_double)_coördOffset'></a>
`coördOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradientInternal(int_int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Basis_ilPSP_MultidimensionalArray_int_ilPSP_MultidimensionalArray_double)_ResultAcc'></a>
`ResultAcc` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_DGField_EvaluateGradientInternal(int_int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Basis_ilPSP_MultidimensionalArray_int_ilPSP_MultidimensionalArray_double)_ResultPreScale'></a>
`ResultPreScale` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
