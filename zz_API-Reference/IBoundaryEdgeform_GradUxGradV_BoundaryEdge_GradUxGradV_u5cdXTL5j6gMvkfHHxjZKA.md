#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IBoundaryEdgeform_GradUxGradV](IBoundaryEdgeform_GradUxGradV.md 'BoSSS.Foundation.IBoundaryEdgeform_GradUxGradV')
## IBoundaryEdgeform_GradUxGradV.BoundaryEdge_GradUxGradV(EdgeFormParams, MultidimensionalArray) Method
the values of \f$ \vec{f}_{0 \ 0 \ l}(\vec{x})\f$   on boundary edges on \f$ \partial \Omega\f$ .  
```csharp
void BoundaryEdge_GradUxGradV(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray GradUxGradV);
```
#### Parameters
<a name='BoSSS_Foundation_IBoundaryEdgeform_GradUxGradV_BoundaryEdge_GradUxGradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
  
<a name='BoSSS_Foundation_IBoundaryEdgeform_GradUxGradV_BoundaryEdge_GradUxGradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_GradUxGradV'></a>
`GradUxGradV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: values of \f$ \vec{f}_{0 \ 0 \ l}(\vec{x})\f$ .<br />  
1st index: edge index<br />  
2nd index: quadrature node<br />  
3rd index: correlates with argument ordering, i.e. index \f$ l\f$ , of trial function;   
           see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')<br />  
4th index: spatial direction of test function ('U') gradient <br />  
5th index: spatial direction of test function ('V') gradient <br />
  
