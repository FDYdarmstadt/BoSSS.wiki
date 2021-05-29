#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IBoundaryEdgeform_UxV](IBoundaryEdgeform_UxV.md 'BoSSS.Foundation.IBoundaryEdgeform_UxV')
## IBoundaryEdgeform_UxV.BoundaryEdge_UxV(EdgeFormParams, MultidimensionalArray) Method
the values of \f$ {f}_{0 \ 0 \ l}(\vec{x}) \f$   on boundary edges on \f$ \partial \Omega \f$ .  
```csharp
void BoundaryEdge_UxV(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray UxV);
```
#### Parameters
<a name='BoSSS_Foundation_IBoundaryEdgeform_UxV_BoundaryEdge_UxV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
  
<a name='BoSSS_Foundation_IBoundaryEdgeform_UxV_BoundaryEdge_UxV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_UxV'></a>
`UxV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output: the values of \f$ {f}_{0 \ 0 \ l}(\vec{x}) \f$ :<br />  
1st index: edge index<br />  
2nd index: quadrature node<br />  
3rd index: correlates with argument ordering (of trial function; see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')<br />
  
