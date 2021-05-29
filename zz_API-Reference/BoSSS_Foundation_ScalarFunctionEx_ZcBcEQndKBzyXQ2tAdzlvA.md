#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## ScalarFunctionEx(int, int, NodeSet, MultidimensionalArray) Delegate
Evaluates the scalar function  
at points specified in node set [nodes](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md#BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_nodes 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).nodes')  
in all cells from [j0](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md#BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).j0') to  
[j0](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md#BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).j0')+[Len](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md#BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_Len 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).Len')-1 and writes them  
to [result](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md#BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_result 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).result').  
```csharp
public delegate void ScalarFunctionEx(int j0, int Len, BoSSS.Foundation.NodeSet nodes, ilPSP.MultidimensionalArray result);
```
#### Parameters
<a name='BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local index of the first cell to evaluate
  
<a name='BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to evaluate
  
<a name='BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_nodes'></a>
`nodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
nodes in reference coordinates, at which the scalar function should be evaluated.  
  
<a name='BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
The output:   
On exit, the value of the DG field at the given nodes are saved there.<br />  
The array is 2-dimensional:  
<list type="bullet">
  <item>1st index: cell index <i>j</i> - <paramref name="j0" />;</item>
  <item>2nd index: node index <i>k</i></item>
</list>
  
### Remarks
This method is vectorized: Here, it means that the Points at which the DG field should be evaluated,  
are given for one cell in reference coordinates, but  
the evaluation is performed for [Len](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md#BoSSS_Foundation_ScalarFunctionEx(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_Len 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray).Len') cells at once.  
