#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IBoundaryEdgeSource_GradV](IBoundaryEdgeSource_GradV.md 'BoSSS.Foundation.IBoundaryEdgeSource_GradV')
## IBoundaryEdgeSource_GradV.BoundaryEdge_GradV(EdgeFormParams, MultidimensionalArray) Method
the point-wise source term \f$ \vec{f}_{0}(\vec{x})\f$  on boundary edges \f$ \partial \Omega\f$ .  
```csharp
void BoundaryEdge_GradV(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray GradV);
```
#### Parameters
<a name='BoSSS_Foundation_IBoundaryEdgeSource_GradV_BoundaryEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
parameters on which  \f$ \vec{f}\f$  may depend on.
  
<a name='BoSSS_Foundation_IBoundaryEdgeSource_GradV_BoundaryEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_GradV'></a>
`GradV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the value of \f$ \vec{f}_{0}(\vec{x})\f$ , which will be multiplied with the test function gradient. <br />  
1st index: edge index<br />  
2nd index: quadrature node<br />  
3rd index: spatial direction of test function ('V') gradient <br />
  
