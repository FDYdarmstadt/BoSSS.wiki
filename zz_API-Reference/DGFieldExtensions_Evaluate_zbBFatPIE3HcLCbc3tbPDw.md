#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGFieldExtensions](DGFieldExtensions.md 'BoSSS.Foundation.DGFieldExtensions')
## DGFieldExtensions.Evaluate(DGField, NodeSet, CellMask) Method
Utility function to evaluate DG fields together with global nodes.  
```csharp
public static ilPSP.MultidimensionalArray Evaluate(this BoSSS.Foundation.DGField f, BoSSS.Foundation.NodeSet NS, BoSSS.Foundation.Grid.CellMask cm=null);
```
#### Parameters
<a name='BoSSS_Foundation_DGFieldExtensions_Evaluate(BoSSS_Foundation_DGField_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_CellMask)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
DG field to evaluate.
  
<a name='BoSSS_Foundation_DGFieldExtensions_Evaluate(BoSSS_Foundation_DGField_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_CellMask)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
node set.
  
<a name='BoSSS_Foundation_DGFieldExtensions_Evaluate(BoSSS_Foundation_DGField_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_CellMask)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional cell mask.
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Global nodes and function values at these nodes;  
1st index: cell index;  
2nd index: node index;  
3rd index: spatial direction  
