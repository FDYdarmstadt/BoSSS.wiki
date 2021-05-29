#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.XDG](BoSSS_Foundation_XDG.md 'BoSSS.Foundation.XDG').[ILevelSet](ILevelSet.md 'BoSSS.Foundation.XDG.ILevelSet')
## ILevelSet.EvaluateGradient(int, int, NodeSet, MultidimensionalArray) Method
Evaluates the gradient of the level set   
at nodes  [NS](ILevelSet_EvaluateGradient_d+ags_gzJvjc5W4PoY11WQ.md#BoSSS_Foundation_XDG_ILevelSet_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_NS 'BoSSS.Foundation.XDG.ILevelSet.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).NS')  
in all cells from [j0](ILevelSet_EvaluateGradient_d+ags_gzJvjc5W4PoY11WQ.md#BoSSS_Foundation_XDG_ILevelSet_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0 'BoSSS.Foundation.XDG.ILevelSet.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).j0') to  
[j0](ILevelSet_EvaluateGradient_d+ags_gzJvjc5W4PoY11WQ.md#BoSSS_Foundation_XDG_ILevelSet_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0 'BoSSS.Foundation.XDG.ILevelSet.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).j0')+[Len](ILevelSet_EvaluateGradient_d+ags_gzJvjc5W4PoY11WQ.md#BoSSS_Foundation_XDG_ILevelSet_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_Len 'BoSSS.Foundation.XDG.ILevelSet.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).Len')-1.  
```csharp
void EvaluateGradient(int j0, int Len, BoSSS.Foundation.NodeSet NS, ilPSP.MultidimensionalArray result);
```
#### Parameters
<a name='BoSSS_Foundation_XDG_ILevelSet_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_XDG_ILevelSet_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_XDG_ILevelSet_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
<a name='BoSSS_Foundation_XDG_ILevelSet_EvaluateGradient(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
### Remarks
The returned vectors don't need to be of unit length;  
