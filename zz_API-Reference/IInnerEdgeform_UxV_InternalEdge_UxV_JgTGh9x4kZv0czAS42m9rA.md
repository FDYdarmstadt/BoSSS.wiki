#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IInnerEdgeform_UxV](IInnerEdgeform_UxV.md 'BoSSS.Foundation.IInnerEdgeform_UxV')
## IInnerEdgeform_UxV.InternalEdge_UxV(EdgeFormParams, MultidimensionalArray) Method
the values of \f$ {f}_{i \ j \ l}(\vec{x})\f$   on interior edges on \f$ \Gamma_{\mathrm{int}} \f$ .  
```csharp
void InternalEdge_UxV(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray UxV);
```
#### Parameters
<a name='BoSSS_Foundation_IInnerEdgeform_UxV_InternalEdge_UxV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
  
<a name='BoSSS_Foundation_IInnerEdgeform_UxV_InternalEdge_UxV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_UxV'></a>
`UxV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output: the values of \f$ {f}_{i \ j \ l}(\vec{x}) \f$:  
- 1st index: edge index  
- 2nd index: quadrature node  
- 3rd index: in and out - coefficients with respect to trial function, i.e. index \f$ i \f$   
             ('U': index 0 corresponds to IN-cell, index 1 corresponds to OUT-cell).   
- 4th index: in and out - coefficients with respect to test function, i.e. index \f$ j \f$   
             ('V': index 0 corresponds to IN-cell, index 1 corresponds to OUT-cell).   
- 5th index: correlates with argument ordering, i.e. index \f$ l \f$ , of trial function;   
             see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')
  
