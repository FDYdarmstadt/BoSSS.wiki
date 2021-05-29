#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.CellEvalGradient(NodeSet, int, int) Method
Evaluates the gradient of all polynomials in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')) within specified cells.  
```csharp
public virtual ilPSP.MultidimensionalArray CellEvalGradient(BoSSS.Foundation.NodeSet NS, int j0, int Len);
```
#### Parameters
<a name='BoSSS_Foundation_Basis_CellEvalGradient(BoSSS_Foundation_NodeSet_int_int)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
<a name='BoSSS_Foundation_Basis_CellEvalGradient(BoSSS_Foundation_NodeSet_int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
index of first cell to evaluate
  
<a name='BoSSS_Foundation_Basis_CellEvalGradient(BoSSS_Foundation_NodeSet_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells to evaluate
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
<list type="bullet">
  <item>1st index: cell index</item>
  <item>2nd index: node index</item>
  <item>3rd index: polynomial index</item>
  <item>4th index: spatial dimension</item>
</list>
