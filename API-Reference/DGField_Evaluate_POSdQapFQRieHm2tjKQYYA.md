#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.Evaluate(int, int, NodeSet, MultidimensionalArray, int, double) Method
Evaluates the field;  
```csharp
public abstract void Evaluate(int j0, int Len, BoSSS.Foundation.NodeSet NodeSet, ilPSP.MultidimensionalArray result, int ResultCellindexOffset, double ResultPreScale);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local index of the first cell to evaluate
  
<a name='BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to evaluate
  
<a name='BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_NodeSet'></a>
`NodeSet` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
nodes to evaluate at  
  
<a name='BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
The output:   
On exit, the value of the DG field at the given nodes are  
<em>accumulated</em> (!) there. Before the values are added,   
the original content is scaled by [ResultPreScale](DGField_Evaluate_POSdQapFQRieHm2tjKQYYA.md#BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultPreScale 'BoSSS.Foundation.DGField.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).ResultPreScale').<br />  
The array is 2-dimensional:  
<list type="bullet">
  <item>
              1st index: cell index <i>j</i> - <paramref name="j0" />;
              </item>
  <item>
              2nd index: node index <i>k</i>, corresponds with 1st index of
              the node set <paramref name="NodeSet" />;
              </item>
</list>
  
<a name='BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultCellindexOffset'></a>
`ResultCellindexOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
An offset for the first index of [result](DGField_Evaluate_POSdQapFQRieHm2tjKQYYA.md#BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.DGField.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).result'),  
i.e. the first result will be written to  
[result](DGField_Evaluate_POSdQapFQRieHm2tjKQYYA.md#BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.DGField.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).result')[[ResultCellindexOffset](DGField_Evaluate_POSdQapFQRieHm2tjKQYYA.md#BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultCellindexOffset 'BoSSS.Foundation.DGField.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).ResultCellindexOffset'),*].  
  
<a name='BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_ResultPreScale'></a>
`ResultPreScale` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
Scaling that is applied to [result](DGField_Evaluate_POSdQapFQRieHm2tjKQYYA.md#BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_result 'BoSSS.Foundation.DGField.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).result') before  
the field evaluation is added  
  
### Remarks
This method is vectorized: Here, it means that the Points at which  
the DG field should be evaluated, are given for one cell in  
reference coordinates, but the evaluation is performed for  
[Len](DGField_Evaluate_POSdQapFQRieHm2tjKQYYA.md#BoSSS_Foundation_DGField_Evaluate(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_int_double)_Len 'BoSSS.Foundation.DGField.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double).Len') cells at once.  
