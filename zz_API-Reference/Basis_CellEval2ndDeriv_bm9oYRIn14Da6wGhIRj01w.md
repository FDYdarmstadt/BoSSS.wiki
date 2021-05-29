#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.CellEval2ndDeriv(NodeSet, int, int) Method
A vectorized evaluation for the 2nd derivative, i.e. the Hessian, in physical coordinates: \f$ \partial^2_{\vec{x}} \phi_{j n} \f$.  
```csharp
public ilPSP.MultidimensionalArray CellEval2ndDeriv(BoSSS.Foundation.NodeSet Nodes, int j0, int Len);
```
#### Parameters
<a name='BoSSS_Foundation_Basis_CellEval2ndDeriv(BoSSS_Foundation_NodeSet_int_int)_Nodes'></a>
`Nodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
<a name='BoSSS_Foundation_Basis_CellEval2ndDeriv(BoSSS_Foundation_NodeSet_int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Index of first cell in the vector
  
<a name='BoSSS_Foundation_Basis_CellEval2ndDeriv(BoSSS_Foundation_NodeSet_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Length of the vector
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
- 1st index: cell  
- 2nd index: node index <em>m</em>  
- 3rd index: polynomial index <em>n</em>  
- 4th index: spatial direction of 1st derivation, <em>k</em>  
- 5th index: spatial direction of 2nd derivation, <em>l</em>  
o, the entry [m,n,k,l] =  
f$   
frac{\partial}{\partial x_k} \frac{\partial}{\partial x_l} \phi_n (\vec{x}_m)  
\f$, where \f$ \vec{x}_m \f$ is the  
<em>m</em>-th vector in the nodeset #[Nodes](Basis_CellEval2ndDeriv_bm9oYRIn14Da6wGhIRj01w.md#BoSSS_Foundation_Basis_CellEval2ndDeriv(BoSSS_Foundation_NodeSet_int_int)_Nodes 'BoSSS.Foundation.Basis.CellEval2ndDeriv(BoSSS.Foundation.NodeSet, int, int).Nodes').  
