#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.XDG](BoSSS_Foundation_XDG.md 'BoSSS.Foundation.XDG').[ILevelSet](ILevelSet.md 'BoSSS.Foundation.XDG.ILevelSet')
## ILevelSet.Evaluate(int, int, NodeSet, MultidimensionalArray) Method
Evaluates the level set   
at nodes [NS](ILevelSet_Evaluate_dM+CP1LjW8vnhUAlFoU6WQ.md#BoSSS_Foundation_XDG_ILevelSet_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_NS 'BoSSS.Foundation.XDG.ILevelSet.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).NS')  
in all cells from [j0](ILevelSet_Evaluate_dM+CP1LjW8vnhUAlFoU6WQ.md#BoSSS_Foundation_XDG_ILevelSet_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0 'BoSSS.Foundation.XDG.ILevelSet.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).j0') to  
[j0](ILevelSet_Evaluate_dM+CP1LjW8vnhUAlFoU6WQ.md#BoSSS_Foundation_XDG_ILevelSet_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0 'BoSSS.Foundation.XDG.ILevelSet.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).j0')+[Len](ILevelSet_Evaluate_dM+CP1LjW8vnhUAlFoU6WQ.md#BoSSS_Foundation_XDG_ILevelSet_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_Len 'BoSSS.Foundation.XDG.ILevelSet.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).Len')-1.  
```csharp
void Evaluate(int j0, int Len, BoSSS.Foundation.NodeSet NS, ilPSP.MultidimensionalArray result);
```
#### Parameters
<a name='BoSSS_Foundation_XDG_ILevelSet_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local index of the first cell to evaluate
  
<a name='BoSSS_Foundation_XDG_ILevelSet_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to evaluate
  
<a name='BoSSS_Foundation_XDG_ILevelSet_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
nodes at wihich to evaluate.  
  
<a name='BoSSS_Foundation_XDG_ILevelSet_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output:   
On exit, the value of the level set.  
The array is 2-dimensional:  
<list type="bullet">
  <item>1st index: cell index <i>j</i> - <paramref name="j0" />;</item>
  <item>2nd index: node index <i>k</i>, corresponds with 1st index of the node set;</item>
</list>
  
### Remarks
This method is vectorized: Here, it means that the Points at which the level set should be evaluated,  
are given for one cell in reference coordinates, but  
the evaluation is performed for [Len](ILevelSet_Evaluate_dM+CP1LjW8vnhUAlFoU6WQ.md#BoSSS_Foundation_XDG_ILevelSet_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_Len 'BoSSS.Foundation.XDG.ILevelSet.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).Len') cells at once.  
